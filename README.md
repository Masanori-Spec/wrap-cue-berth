# WrapCueBerth 1.0

[配布ZIPをダウンロード](./WrapCueBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Rejoin local HLS WebVTT segments on a verified playback timeline.**

HLS subtitle segments can carry different local clocks, a wrapping 33-bit MPEG timestamp map, and full copies of a caption that crosses a segment boundary. A simple concatenation can put those captions at the wrong time or repeat them. WrapCueBerth turns one bounded, complete local subtitle rendition into one standalone WebVTT, with a trace of the exact 90 kHz timing choices. It is deliberately conservative when the source is incomplete or the epoch is ambiguous.

## Try it

Python 3.10+ standard library only. No network, service, key, account, or paid dependency. Use only your trusted local subtitle files.

    python wrap_cue_berth.py inspect examples/native00/rendition.m3u8
    python wrap_cue_berth.py build examples/native00/rendition.m3u8 examples/native00/plan.json my-result

The new output folder contains joined.vtt and report.json. Original files remain unchanged. On a hold (exit 2), only the report is produced for a new output folder. The included original synthetic examples have a discontinuity, local timestamp changes, crossing cues, embedded cue timestamps and wrap; native00 has an 8-second silent MP4 preview. The measured-caption/ and measured-media/ examples correspond to an actual synthetic video-only MPEG-TS with a wrap and a PTS reset between groups.

## Supply verified timing, don't guess

Inspect prints a plan_template. Copy that JSON object into a new plan file and fill/verify it from the corresponding media timing:

- playlist_sha256 and segments_sha256: exact source binding, in playlist order.
- boundaries_tick: strictly increasing absolute playback boundaries in 90,000 ticks per second (one more than the number of segments). The inspect template uses cumulative EXTINF as *hints* only; EXTINF can be rounded, so replace/verify with actual media boundaries.
- anchors: one per discontinuity sequence number; timeline_tick is a known absolute playback instant inside that group, and mpegts is the corresponding raw 33-bit MPEG PTS (0 through 8,589,934,591). A negative/unwrapped PTS measured at exactly that instant is reduced modulo 2^33. Do not use an unrelated PTS, decoding timestamp, header timestamp or arbitrary first sample. A correct common timeline must come from the actual synchronized media. Inspect cannot discover it for you.
- duration_tolerance_tick: allowed difference between each supplied window length and the EXTINF value (template 90 ticks = 1 ms); increase only if justified by verified timing.

For an MPEG-TS video with packet time base 1/90000, a starting point is:

    ffprobe -v error -select_streams v:0 -show_packets -show_entries packet=pts,dts,duration -of json group0.ts

Check the time base and presentation timing, including reordered frames if applicable. For the supplied synthetic measured case group0's first packet PTS is -90,000, equivalent to modulo PTS 8,589,844,592; timeline_tick is 0. Group1 first packet PTS is 900,000, with timeline_tick 360,000. Each group has 20 video frames, 18,000 ticks per frame; verified 2-second subtitle segment boundaries are [0,180000,360000,540000,720000]. This is a fixture-specific calculation, not a general recipe for finding media alignment.

## Method

For each segment, convert local cue milliseconds to a candidate playback tick using its LOCAL/MPEGTS map (an omitted map defaults to 0/0 per RFC 8216), the explicit group anchor, and an unknown integer multiple of 2^33. Intersect the valid multiples for **all** cues whose full intervals must intersect the supplied half-open segment window. Exactly one common multiple is required. Empty segments need no epoch choice; they still participate in coverage checks. This also handles a header reference outside its segment. It does not rely on nearest-PTS guessing.

For identical absolute cues, require equal occurrence counts in every supplied intersecting segment, including across discontinuities. Cue equality includes exact tick endpoints, ID, normalized setting order, text, and transformed internal timestamps. Collapse the repeated segment copies but retain the original multiplicity; distinct overlapping cues remain distinct. Missing, inconsistent or altered crossing copies are held. Cues extending beyond the first or last supplied window retain their full duration if nonnegative. Tick values are retained in the report; WebVTT rounds to milliseconds, nearest with half up (at most 45 ticks / 0.5 ms), including timestamps embedded in payload. Output cue ordering is deterministic. NOTE blocks and header labels are not emitted.

## Scope and limitations

- Complete, unencrypted, simple VOD media playlist ending in ENDLIST, up to 4,096 unique sibling .vtt/.webvtt filenames. No remote URIs, nested paths, symlinks, master playlists, EXT-X-MAP, BYTERANGE, GAP, KEY, live/low-latency or unsupported EXT tags. Each segment must be independently headed WEBVTT. UTF-8 (including BOM), CRLF and LF supported. Files ≤16 MiB each, aggregate ≤128 MiB; up to 400,000 cue occurrences; nonnegative output timeline ≤10^15 ticks.
- Standard numeric timestamps, optional ID, text markup carried through, vertical/line/position/size/align settings, and increasing in-cue timestamps. No STYLE/REGION, region settings, unusual metadata or malformed timing. This is not a full WebVTT conformance validator; renderer styling/markup support differs. If authoring changes cue IDs/settings/text between segment copies, the tool holds instead of guessing.
- Does not extract subtitles, discover/repair missing captions, download media, deduce synchronization, repair arbitrary malformed playlists or create audio. Explicit verified anchors and windows are required, and a false but internally consistent anchor may still produce wrong media sync. No support for clock drift or retiming inconsistent media. No claim that visually identical captions with differing metadata can safely be merged.
- Some consumers coalesce identical events, even though the file retains multiplicity. Exact file-level results are separate from rendering/consumer behavior. Actual HLS player/browser rendering, real production renditions and full media compatibility are untested. Verify synchronization against your own media/player.

## Verification

The independent arithmetic/structural tests have no dependencies. Native tests need installed FFmpeg/ffprobe with WebVTT, libass, libx264 and appropriate fonts. Use fresh output folders.

    python -B tests/test_oracle.py --output oracle-check
    python -B tests/native_ffmpeg.py --output native-check

- 180 synthetic cases, 859 segments, 7,971 source cue occurrences → 3,965 output cues; 4,006 cross-segment copies removed, 441 nonzero wrap counts, nine empty segments, 1,552 internal timestamp occurrences, max 45 tick rounding error. Independent absolute timeline generator and output parser matched; 4,800 brute-force wrap interval cases matched, including ambiguous/no-match cases. 31 deliberately unsupported/inconsistent inputs were held.
- FFmpeg 7.1.6 actual WebVTT parser and stream-copy export: 12 cases, 84 packets both times matched independent timing, text, IDs and settings. 480 silent color frames (27,648,000 RGB pixels) exactly matched independent reference rendering; 432 frames differed from blank.
- Existing same-version FFmpeg direct HLS demux on these 12 inputs produced 120 packets, zero exact start/end matches against reference. Its locally installed WebVTT demux lacks the newer prefer_hls_mpegts_pts option documented by FFmpeg today. This is a specific measured baseline, not a general assertion about FFmpeg releases or HLS players.
- A second native comparison on 12 multiplicity fixtures: 278 authored cue instances preserved structurally; FFmpeg reads 224 packets, coalescing 54 identical events. The file still records the multiplicity.
- Actual synthetic MPEG-TS fixture: two 20-packet video-only groups, near-wrap and reset. FFprobe measured their PTS, one actual modulo wrap; derived anchors gave all seven reference cues. After explicit per-group timestamp reset and concat, 40 decoded video frames (2,304,000 RGB pixels) rendered exactly like independent reference. No audio stream in the two TS files or silent MP4 example, verified by FFprobe.
- verification/ holds JSON results; examples/ contains input segments, plans, joined output and evidence. Native graphics hashes are specific to tested FFmpeg/fonts; on other installations compare actual and reference within that installation.

## Primary references

- [RFC 8216 §3.5 WebVTT and timestamp map, §4 playlist tags](https://www.rfc-editor.org/rfc/rfc8216.html)
- [W3C WebVTT specification](https://www.w3.org/TR/webvtt/)
- [FFmpeg documentation, WebVTT demuxer including timestamp-map support](https://www.ffmpeg.org/ffmpeg-all.html)
- [FFmpeg historical timestamp-map patch discussion](https://ffmpeg.org/pipermail/ffmpeg-devel/2013-December/152503.html)

Timestamp-map playback support already exists. The bounded difference here is offline reconstruction with explicit verified timeline anchors, wrap-uniqueness and complete cue coverage/multiplicity evidence. No claim of novelty, patentability or market demand.

MIT. See README.ja.md and LICENSE.
