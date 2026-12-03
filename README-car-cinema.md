# VLCKit as built into Car Cinema

This fork holds the exact VLCKit source inside the iOS app **Car Cinema** (BlinovLab), as the
GNU Lesser General Public License 2.1 asks of a modified library.

**Tag `car-cinema-1.0.9`** is what was built into Car Cinema 1.0.9: VideoLAN's VLCKit
`e596c1935260207d8e5d5c5ff91989576d2381dc` (master, 2026-11-26) with

- Car Cinema's twelve libVLC patches in `libvlc/patches/90001`–`90012` — applied after VideoLAN's own
  (`0001`–`0012`) on top of libVLC `f7caf7922`, the commit `compileAndBuildVLCKit.sh` names in `TESTEDHASH`.
  The patched libVLC itself, as commits: <https://github.com/Serhii-Blinov/vlc>, tag `car-cinema-1.0.9`;
- `compileAndBuildVLCKit.sh`: the iOS simulator part built for arm64 only (no Intel simulator), and the
  Python 3 used for the build taken from `VLCKIT_PYTHON3_DIR` when set.

**Branch `car-cinema`, after 1.0.9** — for Car Cinema's next release (tagged `car-cinema-<version>` when it
ships): two more libVLC patches, `libvlc/patches/90013` (MKV: a video track's frame duration guessed when it
has no DefaultDuration) and `90014` (input clock: a paced input running ahead is no clock gap below a
minute) — an MKV without DefaultDuration no longer runs ahead by minutes.
Then `90015` and `90016`: FFmpeg 9.0.3 and libxml2 2.15.4 in place of 9.0 and 2.15.3, for their security fixes.
`90017`: FreeType 2.15.0 (HVF driver off); `90018`: the MKV demuxer says once when it guesses a video track's frame duration.
`90019`: the minute of `90014` becomes an input option, `clock-paced-gap` (300 ms by default) — libVLC takes every
HTTP source for a paced input, and a live channel whose clock leapt ahead stood for the leap; Car Cinema asks
for the minute for a film's file only.

Build (Release, arm64 device + arm64 simulator), with Xcode, a Python 3.10 or newer for meson and GNU make
4.4 or newer on `PATH`:

    ./compileAndBuildVLCKit.sh -f -r

The result, `VLCKit.xcframework`, is the dynamic framework Car Cinema carries (`VLCKit.framework` inside
the app), so it can be replaced by one built from this source.

Contact: s.blinov@outlook.com
