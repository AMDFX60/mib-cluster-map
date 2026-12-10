# Development

How it works, what was learned, how to add a firmware, and how to build.
The upstream project, [chopinwong01/mhi2-android-auto-video-vc](https://github.com/chopinwong01/mhi2-android-auto-video-vc),
keeps the original design notes and development story.

## How it works

```text
phone ──USB──► gal (stock Android Auto program)
                 └─ libgal_hook.so: adds a second display, forwards its H.264
                      │  TCP 127.0.0.1:12346
                      ▼
               stream-player: decodes, draws into displayable 3
                      │  display manager: context 70 on display 4
                      ▼
               the unit's hardware encoder ──MOST150──► cluster
```

1. **The hook** (`src/`) is preloaded into `gal` through
   `smartphone_integrator.json`. It registers a second video sink, so the
   phone offers its cluster display, and sends that display's video to the
   player. It depends on the exact layout of `gal`, which is why each
   firmware needs a profile (`src/firmware_profiles.h`). On a build it does not
   recognise, it does nothing.
2. **The player** (`player/opengl_gpu.cc`) decodes the video with FFmpeg in
   software and draws it with `glDrawTextureNV`. At
   the first keyframe it switches the cluster to its window
   (`dmdt dc 70 3`, `dmdt sc 4 70`); at the end it gives the stock map back
   (`dmdt dc 70 33`).
3. **The unit** encodes that window and sends it to the cluster as it does
   the built-in map.

Installer, menu and update scripts are in `scripts/`, `greenmenu/` and
`swdl/`. `tools/` holds the profile finder and the update metadata builder.

## What was learned

These shaped the design; changing them has broken things before.

- **Pace the phone with the display.** The hook holds back each frame's
  acknowledgement until the player has shown it (one byte on
  `/tmp/gal_ack.sock`). Acknowledging on arrival lets the phone raise its
  bitrate past what the unit can show: buffers overflow, keyframes drop, the
  picture breaks into green blocks.
- **Exactly one acknowledgement per frame, never a guess.** The player
  ACKs every frame: when drawn, when a newer one replaces it before it is
  drawn, or at once when it gives no picture (no keyframe yet, the warm-up
  frame, a decode error). Up to 1.4.0-beta1 the hook instead returned the
  credit of everything beyond four outstanding frames as "presumed
  dropped"; with the 720p decoder as the slowest step those frames were
  waiting in the loopback socket, so the phone kept a queue of 2–3 s there.
  Only a leak is still caught: after 3 s of quiet with the player idle,
  outstanding credit beyond one frame goes back (`ack.leak_released`). The
  window itself (`max_unacked`, sink +0x1c) is 3 from 1.4.1, 4 in 1.4.0
  (`GAL_SECONDARY_MAX_UNACKED`); every frame in flight waits in front of the
  decoder, so it bounds the delay. `ack.latency` in the hook log gives hook-to-ACK time once a minute:
  34 to 213 ms on average on the Superb (1.4.0-beta2), about 4 × the decode
  time once the decoder is the limit, against about 2 s with 1.3.0. With 3
  (1.4.1-beta3 car test) 73 to 157 ms, 110 on average against 166 with 4,
  and the same pictures a second in the minutes the decoder was the limit.
- **No frame-parallel decoding.** FFmpeg frame threading holds each frame
  until the next packet arrives, while the phone waits for the
  acknowledgement before sending it: a deadlock that ends at the phone's
  ~300 ms timeout, so 3.3 fps. The player uses low-delay, slice threading.
  What runs in parallel from 1.4.2 is within a picture: the
  deblocking filter on a second thread, two rows of macroblocks behind the
  decoder (`tools/ffmpeg_deblock_thread.patch`), with no picture held back.
  For the same reason the hook ends each frame with an access unit
  delimiter: FFmpeg's H.264 parser only knows a picture is complete when the
  next one starts, and the delimiter is that start.
- **What the phone sends limits the software decoder.** A recorded cockpit
  stream (Google Maps, 1.4.1-beta3 car test): Baseline profile, level 3.1, CAVLC, one
  reference picture, no B pictures, one slice per picture, a keyframe every
  85 to 160 s, and every P picture a reference picture. So slice threads have
  nothing to share (the decoder thread runs at 100 % of one core once the map
  is busy, the unit at 86 to 88 % in all), and `skip_loop_filter` NONREF
  never skips anything. Decode time follows the data per picture, about
  4.5 ms + 2.5 ms per kB. The phone draws the map over the whole 1280x720
  frame, margins included (59 % of it, never shown), and that part cannot be
  left undecoded: when the car drives or turns, map from the margins moves
  into the window, and every P picture builds on the one before until the
  next keyframe.
- **No second hardware decoder.** `libnvss_video.so`, gal's decoder for the
  centre screen, cannot show a second stream on the Skoda (car test
  1.4.1-beta3). On output 1 `NvSSVideoStreamConfigure` fails ("Invalid display
  width/height": the cockpit's display 1 is 0 x 0 in `dmdt gs`, as it is fed
  through the video encoder). On output 0 it configures, but
  `NvMediaVideoMixerBindOutput` finds no free window of the display
  controller ("Window is in use"; gal holds the centre screen's), even when
  NvSS draws onto a display-manager layer. The player's `GAL_PLAYER_DECODER=hw`
  was removed with 1.4.1. Decoding with NvMedia directly into a GL texture
  would be the only way left, with no headers to go on.
- **TCP, not a Unix socket.** On QNX 6.5 a Unix socket has a fixed 5 KB
  buffer that `setsockopt` ignores; a 140 KB keyframe needs 27 round trips and
  the stream falls to 3–4 fps. TCP loopback takes 2 MB buffers.
- **Grant video focus only when the player is ready.** The hook keeps the
  second sink unfocused until the player is connected and the cluster map is
  up, so the phone starts with a fresh keyframe.
- **Keep the centre renderer out of it.** `gal` has one shared renderer;
  routing the second display through it can blank the centre screen.
- **Ten environment entries at most.** `smartphone_integrator.json` drops a
  child's whole `envs` list if it has more than ten. The installer checks.
- **No online shader compiler.** The unit's GLES2 has
  `GL_SHADER_COMPILER == 0`, hence `glDrawTextureNV`.
- **Java patches need an IBM Java 1.2-level compiler.** The interface runs on
  IBM J9; classes from a modern `javac` fail verification and the centre
  screen does not start.
- **The turn-arrows jar breaks the map.** With `VCAndroidAuto.jar` loaded, the
  cluster map goes blank when a route starts, so the installer removes it for
  the map. NavActiveIgnore is needed so a phone route does not end the
  cluster map.

### The connection loop

Once the unit claims Android Auto 1.6 or later (`GAL_DUALSCREEN_AAP_MINOR`
6 or 7), Google Maps stops sending the old
next-turn messages (`0x8004`, `0x8005`) on the navigation service and sends
`0x8006` (NavigationState) and `0x8007` (NavigationCurrentPosition) about once
a second instead. The 2018 receiver does not know them and replies "unexpected
message"; the phone treats that as a protocol error and resets the link, every
~17 seconds. The hook interposes `MessageRouter::sendUnexpectedMessage` and
drops that reply while the cluster sink is registered
(`GAL_FIX_SUPPRESS_UNEXPECTED`, on). The navigation service id is assigned at
start-up (12 here); read it from the `event=service.class` log line.

The newer messages are not translated, so at 1.6 and later the Java side
gets no turn data. Up to 1.5 the phone still sends the old pair and the
arrows jar's pictograms work, with the map shown at every version from 1.2
to 1.7 (#4: SEAT `P4709`, 2 to 5 work, 6 does not). The shipped settings
therefore claim 1.5.
`kamgurgul/mib2q-carplay` rewrites `0x8006`→`0x8004` and `0x8007`→`0x8005`
before `gal` routes them; porting that is the place to start for both at once.

### Zoom

No input was found that makes the phone zoom the map it draws for the
cluster. Rotary, D-pad and zoom keys on the cluster input channel do nothing
(the phone binds only the keys advertised: 23 and 65536); rotary on the main
channel moves a highlight on the centre screen; pinching the centre map does
not move the cluster map. kamgurgul found the same on Audi, and Google
describes cluster displays as non-interactive. The test harness is
`GAL_INPUT_INJECT=1` with `scripts/experiments/zoom_test.sh`. A local
crop-and-enlarge in the player is possible but was not built.

## Adding a firmware

Two people are usually involved: an owner with the car, who collects the
files ([Install guide](Install.md#getting-your-unit-added)), and a porter who
can read ARM disassembly.

1. **Propose a profile:**

   ```sh
   pip install capstone
   python3 tools/find_profile.py porting_X/gal porting_X/libautoreceiver.so MHI2_ER_XXXXX_Pxxxx
   ```

   It prints the three fingerprint addresses (exact), the handler constructor
   and its call site (a proposal), a comparison of the receiver library with
   P4521's, and a table entry plus a `GAL_PROFILE_TRIAL=` line. It stops
   without a proposal if a fingerprint symbol is missing or there is not
   exactly one call site.
2. **Check what the tool cannot see,** with `tools/armre.py <file> dis <symbol-or-0xaddress>`:

   | Field | Confirm |
   |---|---|
   | `ctor`, `handler_size` | `operator new(size)` then the constructor, which stores vtable pointers inside `_ZTVN3gal25CVideoSinkCallbackHandlerE` (five on P4521) |
   | `ctl_config_off`, `ctl_creator_off` | the 2nd and 4th call arguments are `controller + offset`: the configuration source and the renderer-creator pointer |
   | `h_cfg_count_off`, `h_cfg_data_off`, `cfg_entry_size` | the handler's entry count and array of entries starting with resolution and frame rate. The tool reads them from the constructor's copy of the table (`add REG, r4, #X`, the three words at X cleared, `mov r0, REG`); they differ between generations: +0x80/+0x84 on P4521, +0x78/+0x7c on VWG11 |
   | `settings_first`, `settings_last`, `stock_displayable` | the renderer settings block copied into the handler; the stock window id (59 on VW) may be in it (not derived) |
   | the receiver library | if not byte-identical to P4521's (`b04cb5cf…`) or VWG11 K3342's `libautoreceiver_qnx.so.1` (`c4b06d69…`), re-check the hook's object offsets in it: endpoint open flag/channel (+4/+5), router (+8), service id (+12), the VideoSink vtable slots, sink session (+0x18), codec (+0x14), max unacked (+0x1c), configuration vector (+0x40/+0x44, 8-byte entries), and the message offsets in `receiver_layout` (`src/video_sink_hook.c`) |

   The hook knows two receiver generations. P4521's protobuf messages have an
   unknown-field string at +0x08, and the hook writes the fields gal's schema
   lacks (display id and type, UiConfig, the cluster input service) into it.
   VWG11's older receiver has a five-argument `addSupportedConfiguration` and
   no unknown-field strings, so the hook adds the same bytes to the encoded
   service discovery response in `MessageRouter::queueOutgoing` instead; the
   log line is `discovery.rewrite`. A receiver that has the seven-argument
   function is treated as P4521's, the five-argument one as VWG11's.

   Also compare the cluster values in `info.txt` with P4521's: stock map
   window 33, context 70, display 4. The player has these fixed today; a unit
   with different values needs them made configurable.
3. **Trial without a rebuild:** put the `GAL_PROFILE_TRIAL=` line in
   `ClusterMap/gal_dualscreen.conf` and install from the green menu, the
   software update or SSH. The installer accepts an untested train only when
   a trial line names it. A trial is used only if its fingerprints match the running `gal`,
   and the hook checks the constructor's first instruction before each use.
   In the log: `firmware.trial result=selected`, then
   `secondary.video_config result=success`, `secondary.register result=success`
   and `aap.frame.framing ... annex_b=yes`. A wrong profile can crash `gal`,
   which the unit restarts; nothing else is touched.
4. **Make it permanent:** this is data, not code. Add one line to
   `config/profiles.conf` with TESTED 0, and open a pull request with the tool
   output and log lines. TESTED becomes 1 after a drive: map up, route started,
   phone unplugged and replugged. Then add a `train` line with `map`, plus
   `navignore` or `arrows` once owners have shown those work. The hook, the
   installer and `profile_check` all read this one file; nothing is rebuilt. A
   train whose `gal` matches an existing profile needs no change to install,
   only a `train` line to be listed as tested.

The turn-arrows jar is a separate port: it replaces Java classes of the
unit's interface and has to be rebuilt against that firmware's `lsd.jxe`
(the 55 MB collect entry copies it) in
[our fork](https://github.com/MacsInSpace/mib2-android-auto-vc) of
[adi961's project](https://github.com/adi961/mib2-android-auto-vc), which
adi961 no longer maintains. Its README lists our changes; the bundled jar is
the fork's release, built against `P4521` and car-tested there. adi961's
builds worked on the other `arrows` trains in `config/profiles.conf`; the fork's changes
still need a test on those. Keep the unit's `lsd.jxe` out of git: it is
firmware.

## Building

Needs Docker. On Apple Silicon the toolchain runs under emulation and the
first build takes 30–60 minutes.

```sh
./build_local.sh toolchain  # once: the toolchain image, from a pinned commit of its repository
./build_local.sh            # hook, helper, FFmpeg, player, dist/sdcard and the release zip
./build_local.sh player     # only the player; also: hook, package
RELEASE_VERSION=v1.4.0-skoda ./build_local.sh   # name the package (default: the commit)
```

`toolchain` is the same build as `git clone
https://github.com/luka-dev/qnx65-armv7-toolchain` and `./host-scripts/qnx-run.sh
build 8.5` there, which still works on macOS and Linux. If ftp.gnu.org refuses
connections, build from a clone with https://mirrors.kernel.org/gnu/ in its
Dockerfile (the checksums are pinned).

FFmpeg 6.1.5 is downloaded, checked and built on first use, with NEON for the
Cortex-A9. This unit's QNX kernel stops a NEON load or store of 16 or 32-bit
elements that is not aligned to the element size (SIGBUS), which Linux and
Android allow; six of FFmpeg's H.264 routines make such accesses (1.3.0-beta2
crashed in one at every start). 1.3.0 to 1.4.0 left them to FFmpeg's C code.
From 1.4.1 `tools/ffmpeg_patches.py` rewrites them with byte-element
accesses, which need no alignment (`tools/ffmpeg_qnx_aligned.patch`), and
fails the build if a scan of the decoder's NEON files still finds one. It
also applies `tools/ffmpeg_deblock_skip.patch` (1.4.1-beta2): FFmpeg has no
fast deblocking set-up on ARM (no `h264_loop_filter_strength`), so for every
macroblock it fills the filter caches and works out the edge strengths in C,
10 to 20 % of the decoding work, even where nothing is filtered. The patch
skips that for an inter 16x16 macroblock without coefficients whose
neighbours move the same way (a map moving as a whole), where the strength
is 0 on every edge. `tools/ffmpeg_intra_neon.patch` (1.4.2) adds the
filters for edges next to an intra-coded block (strength 4) in NEON, which
FFmpeg has only for aarch64: on 32-bit ARM they ran in C, about 1,400
instructions an edge against 130 for the normal NEON filter, and Google
Maps codes new map that comes into view as intra blocks.
`tools/ffmpeg_deblock_thread.patch` (1.4.2) moves the deblocking
filter off the decoder thread when a picture is one slice, as the phone
sends it: `decode_slice()` hands each finished row of macroblocks to a
second thread, which runs FFmpeg's own `loop_filter()` on it with a copy of
the slice context, in the same order. It stays two rows behind, because
filtering row y changes the bottom of row y - 1 and all of row y, while
decoding row y + 2 needs row y + 1 unfiltered for intra prediction; the
decoder therefore runs with `deblocking_filter = 0`, as FFmpeg's own
postponed filtering does. At the end of the slice the decoder waits for
the row in progress (raising the thread's priority meanwhile) and filters
what is left itself, so a thread starved of CPU costs at most a row. The
player gives it priority 10 (`GAL_PLAYER_DEBLOCK_THREAD`,
`GAL_PLAYER_DEBLOCK_PRIORITY`; 11 in 1.4.2) and logs once a minute how much
of the rows it took (`deblock:`). The decoder runs at 16, as gal spawns the
player; the unit's interface at 13 and 14; its background programs, its own
navigation most of all (about 0.6 of a core), at 10. At 9 (1.4.2-beta2) the
thread got a third of a core and 58 to 69 % of the rows, the decoder 12 %
less time a picture than 1.4.1 (car test, same data rate); at 11 (1.4.2) it
got about half a core and 95 %: 18.5 % less time a picture, about 25
pictures a second and 90 ms behind the phone, with the unit's processor
fully used while the map moves (27 of 32 samples at 99-100 %, against none
at 9; no audio drop-outs or timeouts in the system log; the navigation got
less). That full use had a cost the logs did not show: menus felt slow,
because the work behind them (the Java interface's worker threads, media,
the file system) runs at 10 too, and 11 always came first. 1.4.3 therefore
runs the thread at 10, where it takes turns with them (not measured in the
car yet). All four patches give FFmpeg's C code's pictures bit for bit.

Where the decoding work goes (`tests/neon/run.sh prof`, map-like streams,
1.4.1-beta1): entropy decoding and macroblock set-up 21 to 31 %, motion
compensation and reconstruction 39 to 42 %, deblocking 23 to 36 % (more on
the dark map), of which the filters themselves (NEON) are only a few per
cent. The stream recorded on the Superb (1.4.1, first 600 pictures, 19.1
million instructions a picture) has more intra blocks: entropy decoding
28 %, deblocking 43 % (C set-up 22 %, NEON filters 10 %, the intra filters
then still in C 10 %), the rest 29 %. With the intra filters in NEON
(1.4.2) 9.1 % fewer instructions there and 7.6 % over the whole 120 s
(in the car about 3 to 6 % less decoding time: the unit spends much of it
waiting for memory). With the deblocking thread (1.4.2) the decoder
thread executes 11.3 million instructions a picture there instead of 17.4
(35 % fewer); the thread takes 92 % of the rows, the decoder finishes the
rest at each picture's end.
Allowing unaligned loads in the C code would save only 3.5 %. Switching deblocking off (`GAL_PLAYER_DEBLOCK=all`) saves 23 to 41 %,
but the errors then build up from picture to picture until the next
keyframe, which the phone sends about once a minute: down to 19 dB on the
night map stream, plainly visible. Not an option.

**Testing the NEON code on a PC:** `tests/neon/run.sh` (docker; about
15 minutes the first time) builds QEMU for ARM patched to fault misaligned
accesses as the unit does, and FFmpeg as shipped, as 1.4.0 and as now. It
decodes test streams made from the cockpit photos with each and compares
every picture with FFmpeg's C code, and runs FFmpeg's checkasm. FFmpeg as
shipped must stop in `ff_h264_h_loop_filter_luma_neon` at the same
instruction as in the car, or the check itself is broken. The deblocking
thread is checked the same way, as the player runs it (two slice threads)
and with one, in the emulator and on the PC's own cores, and under
Valgrind's Helgrind, which reports memory the two threads touch without a
lock in between.
`tests/neon/run.sh prof` counts the instructions per picture (1.4.1-beta2:
7 % fewer than 1.4.0 on the day map stream, 14 % on the night map, 21 % at a
low data rate; 1.4.2-beta1 on the Superb's recorded stream: 17.3 million,
23 % fewer than 1.4.0 and 10 % fewer than FFmpeg's own NEON build). A stream recorded in the car (`GAL_PLAYER_RECORD`) can be
put beside the test streams in the volume's `streams` folder (the 1.4.2
numbers come from the first 600 pictures of the Superb's, kept there as
`car600.h264` and not in the repository, as it shows where the car drove).

The software update copies the menu screen to the unit only when its
version there is higher than the installed one. The green menu's Install
puts the package's screen in place itself after an install has worked,
whenever it differs from the unit's (its entries pointed at the card it runs
from), so a rebuilt package with the same version also brings its menu
along. `tools/make_metainfo.py`
derives it from the package name: `X.Y.Z-betaN` counts as
X·10000 + Y·1000 + Z·100 + N and a release as N = 99, whatever follows
(`-skoda`). So `v1.4.0-beta2` is 14002 and `v1.4.0` 14099: just count the
version up.

**Windows:** run the same commands from Git Bash, with Docker Desktop (WSL 2)
running. `build_local.sh` notices and works around what differs there: it
turns off Git Bash's path conversion for docker, finds Docker Desktop's
command line if it is not on the PATH, builds on a copy inside the container
(the SDP's 32-bit binutils fail with "Value too large for defined data type"
on a Windows folder), keeps FFmpeg in the docker volume
`mib-cluster-map-ffmpeg`, and packages in a Python container when python3 or
zip is missing. Build the toolchain with `./build_local.sh toolchain`, not from
a Windows clone: Git there turns the repository's symlinks into text files.

Before it packs a card, the build refuses scripts the unit cannot run as
written: `tools/check_scripts.py` (commands and syntax units lack),
`tools/unit_shell_lint.py` with its own test `tests/unit_shell_lint_test.sh`
(from upstream: shapes the unit's shell, PD KSH 5.2.14, treats differently
from dash and ksh93, above all a block that ends in a failed `&&` list, which
stops a `set -e` script there; write `if A; then B; fi` or `A && B || :`), and
`tests/regression_guards.sh` (faults that once reached a car: the master
switch, `set -eu` in the installer, every green-menu script packed).

## Testing on a car

Change one thing per run, and record the firmware, the package build
(`SHA256SUMS.txt`), the settings file, the hook and player logs, and the phone
and app versions. Save logs before rebooting. A result from one car is a
result for that car and firmware; say so when reporting it.

## Android Auto 1.6+ navigation

From protocol 1.6 Google Maps replaces `0x8004`/`0x8005` (next turn,
distance) with `0x8006 NavigationState` and `0x8007 NavigationCurrentPosition`.
This unit's receiver was built against 1.2 and rejects them, which is why the
turn pictograms stopped at `GAL_DUALSCREEN_AAP_MINOR=6` (#4).
`src/nav_translate.c` decodes the new pair in `routeMessage` and writes the old
one over it, in place, so the stock endpoint and the arrows jar see what they
always did. It also maps the new status 3 (rerouting) to 1 (active). The 1.7
schema and manoeuvre table come from
[kkrvch/mib-std2-kombibridge](https://github.com/kkrvch/mib-std2-kombibridge)
(its author invited reuse in that project's issue #5, and lito69 pointed us
to it in #4: thank you both); the legacy field numbers
are this receiver's own `k*FieldNumber` symbols. Host test:

```sh
cc -I src tests/nav_translate_test.c src/nav_translate.c -o /tmp/navtest && /tmp/navtest
```

Lanes and the distance and time to the destination are decoded by kombibridge
but have no field in the old messages. Showing them on the cockpit needs the
Java side (its `LaneGuidance`, `DistanceToDestination` and `TimeToDestination`
BAP functions), which is not part of this project yet.
