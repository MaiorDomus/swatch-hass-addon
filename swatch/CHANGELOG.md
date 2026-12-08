# Versions

## 3.2.36-local

Pull in latest swatch changes: `brightness_fallback.min_brightness` is optional;
without it a zone only reports the measured `brightness`.

## 3.2.35-local

Pull in latest swatch changes: zones can set `brightness_fallback` (a region of
the frame and a `min_brightness`), so an object counts as present when its
color match fails but that region is bright enough, e.g. a light hidden behind
something while its glow stays visible.

## 3.2.34-local

Pull in latest swatch changes: voice satellites support Home Assistant
2026.12's wake word verification (Labs: Next-generation voice). When Home
Assistant asks for it, each detection sends the wake word's audio along and
the run waits for Home Assistant to accept or reject it (`wake_word_audio`,
on by default). Needs aioesphomeapi 46.28+.

## 3.2.33-local

Pull in latest swatch changes: gesture zones can have their own
`active_entities`, so a zone is only checked while someone is in it.

## 3.2.32-local

Pull in latest swatch changes: voice satellites send unchanged audio
settings with each run (Home Assistant 2026.12 otherwise turns the mic
volume to 0), and can start a run from a held hand gesture (`gesture`,
MediaPipe on the camera's video). Dockerfile: installs mediapipe with
`--no-deps` and libegl1/libgles2.

## 3.2.31-local

Pull in latest swatch changes (voice satellites support Home Assistant
timers: `timer_sound`, `timer_rings`; a finished timer rings on the
camera speaker).

## 3.2.30-local

Pull in latest swatch changes (audio monitors get `level_band_hz`,
`tone_band_hz`/`min_tone_prominence_db` and `level_median_seconds`, to
tell a fan's motor tone apart from TV bass). Dockerfile: Python pinned
to 3.14 (`python:3-bookworm` moved to 3.15, which onnxruntime has no
wheels for yet).

## 3.2.29-local

Pull in latest swatch changes (voice satellites get
`listening_light_blinks`, blinking the camera's status light when they
stop listening, as a silent alternative to `done_sound`). No Dockerfile
changes.

## 3.2.28-local

Pull in latest swatch changes (voice satellites can use openWakeWord
`.onnx` models from `wake_word_dir`, e.g. one trained on your own voice,
and get `listening_light` to show on the camera's status light that
they're listening; adds the onnxruntime dependency). No Dockerfile changes.

## 3.2.27-local

Pull in latest swatch changes (audio monitors get `quiet_off_seconds`,
switching off sooner once the hum itself goes quiet while loud but
unsteady audio still waits out `min_off_seconds`). No Dockerfile changes.

## 3.2.26-local

Pull in latest swatch changes (voice satellites send replies straight to
the camera instead of through a Protect public-API talkback session,
which left the speaker humming after every reply; the old way is behind
`talkback_via_api`). No Dockerfile changes.

## 3.2.25-local

Pull in latest swatch changes (voice satellites: new `wake_word_threshold`
to make the wake word more sensitive for a camera across the room). No
Dockerfile changes.

## 3.2.24-local

Pull in latest swatch changes (voice satellites play a soft rising tone
when they start listening and a falling one when they stop; turn off
with `wake_sound` / `done_sound`). No Dockerfile changes.

## 3.2.23-local

Pull in latest swatch changes (voice satellites: mic audio is held back
until Home Assistant confirms the run, so the first word of a command is
no longer cut off; replies are downloaded before playing, fixing the
"Input/output error" every reply was logged with). No Dockerfile changes.

## 3.2.22-local

Pull in latest swatch changes (voice satellites: new
`protect.speaker_volume` to set the camera's speaker volume, and the
"stop" word is now off by default -- the camera hears its own reply and
the stop model kept cutting replies off). No Dockerfile changes.

## 3.2.21-local

Pull in latest swatch changes (voice satellites now log in to UniFi
Protect at startup instead of on the first reply, and a playback that
never finishes is stopped after a time limit -- the first announcement
after a restart could hang and leave the satellite "busy", failing Home
Assistant's connection test). No Dockerfile changes.

## 3.2.20-local

Pull in latest swatch changes (new `voice_satellites`: turns a camera's
microphone into a Home Assistant Assist satellite with a local wake
word, served over the ESPHome native API, with replies played on the
camera's speaker through UniFi Protect talkback; audio monitors and
voice satellites on the same camera now share one RTSP stream). Also
publishes port 6053/tcp for a voice satellite's ESPHome API (the
default `port`; a second satellite would need another port listed in
this config.yaml). No Dockerfile changes.

## 3.2.19-local

Pull in latest swatch changes (new optional `min_band_level_db` for
audio monitors: an absolute loudness floor on just the low band, so a
hood fan is still detected with a video or podcast playing loudly on
top, and short bass-heavy sounds like a coffee grinder or a video on
its own don't read as the hood). No Dockerfile changes -- this bump
exists purely to trigger a fresh git clone of the swatch repo per the
3.2.1-local cache-busting fix.

## 3.2.18-local

Pull in latest swatch changes (detection history cleanup no longer
deletes an object's row while it's still "on", which used to silently
drop its eventual off-time from /api/detections history; snapshot
retention no longer deletes today's snapshots right after New Year's
or leaves Feb 29 snapshots stranded for years in non-leap years; the
zone= filter on /api/detections now actually matches instead of
always returning empty; the Color Playground UI no longer crashes the
mask preview on every slider drag; and a couple of smaller
correctness/efficiency fixes). No Dockerfile changes -- this bump
exists purely to trigger a fresh git clone of the swatch repo per the
3.2.1-local cache-busting fix.

## 3.2.17-local

Pull in latest swatch changes (color_variants can now override an
object's area/shape thresholds per variant -- e.g. a light that
blooms much larger in-frame at night than during the day can have a
separate max_area for its night variant instead of missing detection
entirely; time_range windows spanning midnight, like 22:00-06:00, now
apply correctly instead of never matching; and camera snapshot
fetches are hardened against network errors so a hiccup can't
silently and permanently stop detection for a camera). No Dockerfile
changes -- this bump exists purely to trigger a fresh git clone of
the swatch repo per the 3.2.1-local cache-busting fix.

## 3.2.16-local

Pull in latest swatch changes (the kitchen-hood audio monitor no
longer gets fooled by a podcast or other speech/music playing near the
camera while the fan is running -- spectral flux comparison is now
restricted to a low-frequency band where the fan's noise concentrates,
with an energy-floor check so FFT leakage can't be mistaken for a
steady hum). No Dockerfile changes -- this bump exists purely to
trigger a fresh git clone of the swatch repo per the 3.2.1-local
cache-busting fix.

## 3.2.15-local

Pull in latest swatch changes (dashboard camera snapshots no longer
crop the top/bottom off -- fit the whole frame with bars on the sides
instead). No Dockerfile changes -- this bump exists purely to trigger
a fresh git clone of the swatch repo per the 3.2.1-local cache-busting
fix.

## 3.2.14-local

New colorful filled-fan icon (coral/amber/teal) replacing the old
single-color teal outline -- this add-on's own icon.png is already
updated directly in this repo; this bump also pulls in the matching
favicon/PWA icon changes from the swatch repo. No Dockerfile changes --
this bump exists purely to trigger a fresh git clone of the swatch
repo per the 3.2.1-local cache-busting fix.

## 3.2.13-local

Pull in latest swatch changes (fix a crash when selecting text in the
highlighted config.yaml viewer). No Dockerfile changes -- this bump
exists purely to trigger a fresh git clone of the swatch repo per the
3.2.1-local cache-busting fix.

## 3.2.12-local

Pull in latest swatch changes (syntax highlighting for the Settings
config.yaml viewer). No Dockerfile changes -- this bump exists purely
to trigger a fresh git clone of the swatch repo per the 3.2.1-local
cache-busting fix.

## 3.2.11-local

Pull in latest swatch changes (camera cards now full-width, matching
the audio monitor/activity table; Settings page now actually works and
shows the raw config.yaml, read-only -- the sidebar link was previously
a dead end). No Dockerfile changes -- this bump exists purely to
trigger a fresh git clone of the swatch repo per the 3.2.1-local
cache-busting fix.

## 3.2.10-local

Pull in latest swatch changes (fix the dashboard being unusable behind
a reverse proxy that forces SSL -- API calls always used http://
regardless of the page's own scheme, which browsers block as mixed
content on an https page). No Dockerfile changes -- this bump exists
purely to trigger a fresh git clone of the swatch repo per the
3.2.1-local cache-busting fix.

## 3.2.9-local

Pull in latest swatch changes (dashboard layout: audio monitors and
the Recent Activity table now stack full-width below the camera grid
instead of sharing narrower grid cells; Recent Activity now shows 10
rows instead of 5). No Dockerfile changes -- this bump exists purely
to trigger a fresh git clone of the swatch repo per the 3.2.1-local
cache-busting fix.

## 3.2.8-local

Pull in latest swatch changes (dashboard "Recent Activity" table
showing the last 5 on/off transitions across all objects and audio
monitors; fixed detection history retention never actually deleting
anything -- now also prunes audio monitor history via a new
audio_monitors retain_days setting). No Dockerfile changes -- this
bump exists purely to trigger a fresh git clone of the swatch repo per
the 3.2.1-local cache-busting fix.

## 3.2.7-local

Fix two Supervisor deprecation warnings: `map`'s `config:rw` is
replaced with the `homeassistant_config` type (kept mounted at /config
via an explicit `path`, so CONFIG_FILE doesn't need to change), and
`armv7` is dropped from `arch` (removed by Supervisor).

## 3.2.6-local

Pull in latest swatch changes (object detection debounce now tracks
real elapsed time instead of counting auto_detect ticks -- fixes
longer-than-configured false-negative stretches; morphological closing
smooths noisy color-match blobs to raise solidity margin on small/noisy
objects). No Dockerfile changes -- this bump exists purely to trigger a
fresh git clone of the swatch repo per the 3.2.1-local cache-busting
fix.

## 3.2.5-local

Pull in latest swatch changes (dashboard auto-refresh with a
configurable interval dropdown -- Off/2s/5s/10s/30s/60s). No Dockerfile
changes -- this bump exists purely to trigger a fresh git clone of the
swatch repo per the 3.2.1-local cache-busting fix.

## 3.2.4-local

Pull in latest swatch changes (fix color_lower/color_upper being
matched against the wrong channels -- they were documented and produced
as R,G,B but matched against the image's native BGR order with no
reordering, so the first value gated Blue and the third gated Red;
color configs with a real R/B split need those two swapped to keep
matching the same color as before). No Dockerfile changes -- this bump
exists purely to trigger a fresh git clone of the swatch repo per the
3.2.1-local cache-busting fix.

## 3.2.3-local

Pull in latest swatch changes (debounced object/zone detection --
fixes flickering false negatives on small/noisy objects, new per-object
min_on_seconds/min_off_seconds config). No Dockerfile changes -- this
bump exists purely to trigger a fresh git clone of the swatch repo per
the 3.2.1-local cache-busting fix.

## 3.2.2-local

Pull in latest swatch changes (per-zone live detection status on the
dashboard). No Dockerfile changes -- this bump exists purely to trigger
a fresh git clone of the swatch repo per the 3.2.1-local cache-busting
fix.

## 3.2.1-local

Fix rebuilds silently reusing a stale checkout of the swatch repo forever --
the Dockerfile's `git clone` step had no cache-busting, so every "Rebuild"
after the very first install kept the exact source it cloned that first
time, no matter what actually changed upstream since. It's now tied to
Supervisor's own BUILD_VERSION build-arg, so bumping this version (which
you already need to do to get Supervisor to rebuild at all) also forces a
fresh clone.

## 3.2.0-local

Switch to a local build instead of pulling a prebuilt image -- this fork
isn't published to crzynik's Docker Hub, so Supervisor now builds the image
directly on install/update from a Dockerfile that pulls in the swatch repo
source and builds the frontend itself. Adds audio_monitors support (listens
to a camera's RTSP audio for sustained mechanical noise, e.g. a kitchen hood
fan) -- see the swatch repo's docs/config.md.

## 3.1.0

Adjust config so no dockerfile image is needed to be kept in backups

## 3.0.4

Fix crash where no object result is returned due to bad image

## 3.0.3

Fix crash when only one variant is named

## 3.0.2

Fix db path creation

## 3.0.1

Fix end time being updated for finished events

## 3.0.0

Objects are now tested based on bounding boxes that are created around clusters of pixels.

- Release Notes: https://github.com/NickM-27/swatch/releases/tag/3.0.0-beta1

## 2.2.3

Add more structured logs and fix db file not working correctly.

## 2.2.2

BREAKING: Move all swatch data to /media/swatch/... so it is all contained. 

