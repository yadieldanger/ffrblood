# Porting ledger: upstream fframes v1.5.0 -> ffrblood on Blood

Reference: `dmtrkovalenko/fframes`, crate version `1.5.0`, inspected at commit
`5a062f9a5ff783ef30f8a47344eb3b45b4df9754` (sparse checkout of `fframes`, `svgr-macro`,
`webvtt-parser`, `examples/hello-world`).

Target: Blood `0.0.22`, pure Blood std + upstream packages `svg` and `image`. No Rust code,
`unsafe`, FFI, bindgen, or embedded interpreter is present in this package.

Legend: **Done** = native behavior with tests or verified output; **Partial** = useful subset
shipped with named gaps; **Not started** = upstream surface acknowledged but absent; **External
tool** = deliberately delegated outside Blood.

## Core behavior

| Upstream | Blood file | Status | Notes |
|---|---|---|---|
| `Color`, `hex`, `hex_num`, `rgb`, `rgba`, `with_alpha`, transparency predicates | `color.blood` | Done | `from_u32` corresponds to const `hex_num`. Malformed digits return black rather than panicking. |
| `Color` display / animatable / constants | `color.blood` | Done | `to_svg_string`, `interpolate_color` with f64 channel arithmetic and truncation. `blend_pixel` is a port extension used by text compositing. |
| `time_base::seconds_to_frames` and constants | `time.blood` | Done | `1e-3` frame snap, `4*f32::EPSILON` noise tolerance, negative/NaN/infinity behavior. |
| `Frame` index/global_index/fps/seconds/conversions/offset/into_global | `animation.blood` | Done | Animatable upper bounds replace generic `Animatable`; typed evaluators are provided instead. |
| `Duration` arithmetic and resolution | `time.blood` | Partial | `Seconds`, `Frames`, `Auto`, structural `Add`/`Sub` with saturating subtraction. `Probed { seconds }` is the native input for media durations; `AudioMap` and `media_probe`/`Clip.probe_duration` supply audio lengths and header-probed WAV/MP4 durations. Audio-map tail inference into `Auto` is not implemented. |
| `animation::cubic_bezier` | `easing.blood` | Done | Closed-form Cardano/trigonometric inversion, presets, endpoints and identity curves. |
| `animation::spring` + runtime | `easing.blood` | Done | Closed-form under/critically/over-damped solve; upstream's settlement heuristic and its `elapsed * frame_duration` return are kept verbatim. |
| `animation::Easing`, `KeyFramesAnimation::new` | `animation.blood` | Done (native API) | Sorted keyframes, explicit end, next-keyframe duration, spring inferred duration, hold segments, initial from-hold, total duration and final value. Evaluators: `f32_at`, `f64_at`, `color_at`, `transform_at`. |
| `KeyFramesAnimation::animate` / `animate_loop` / `Frame::animate_runtime` | `animation.blood` | Done | Available through typed helpers; Blood has no operator/trait overloading here. Loop variants exist for f64, Color and Transform. |
| `Animatable` tuples | - | Not started | f32/f64/Color/Transform covered. Tuple interpolation helpers are not yet exposed. |
| `timeline!`, `svgr!`, `option_literal!`, `option_duration!` macros | `animation.blood`, `markup.blood` | Replaced | Rust proc macros cannot compile as Blood. Builders replace them; upstream Rust source is not a drop-in API. |
| `Transform`, `Rotate`, `Scale`, display, SVG matrix conversion | `transform.blood` | Done | Accumulation order and `svgrtypes::Transform` product preserved; default order translate -> rotate -> scale -> skewX -> skewY. `matrix()` and `apply()` expose the affine result. |
| `Svgr` runtime shell | `markup.blood` | Partial | `Svgr` stores markup; real authoring uses `SvgNode`/`SvgDocument`. Tree supports recursive groups, attributes, escaping, serializing to XML. |

## Timeline addressing

| Upstream | Status | Notes |
|---|---|---|
| `TimeSpec` point/range grammar | Done in `time.blood` | Frames (`120`, `120f`), seconds, milliseconds, clock colon forms, percentages, start/end, relative `scene@offset`, `Name[n]`, `#index`, `a..b`, open ends, `all`/`*`, case/space/dash/underscore scene normalization. |
| `TimelineIndex` queries | Done in `time.blood` | `new`, `scenes_at`, `duration_in_seconds`, `resolve_frame`, `resolve_range`, typed `TimeSpecError`. |

Edge-case differences have not been exhaustively differential-tested against the Rust crate;
the included vectors cover the documented frame conversion, names, offsets and range forms.

## Text and rendering

| Upstream | Blood file | Status | Notes |
|---|---|---|---|
| `svgr!` SVG tree -> markup | `markup.blood` | Done (native API) | Generic tree rather than compile-time typed SVG DOM. |
| CPU tiny-skia vector renderer | `raster.blood` + vendored `vendor/svg` fork | Partial | Geometry is rasterized by the pure-Blood `svg` package fork wired through `package.blood` Dep `.Path { path: "vendor/svg" }` and `workspace.blood`; radial gradients are supported. Missing features are listed below. |
| PNG output | `raster.blood` + upstream Blood `image` package | Done | In-process RGB8/RGBA8 PNG through `image.png_encode`. |
| MP4/H.264 encoder + muxer | `video.blood` + FFmpeg process | External tool | Blood renders raw straight RGBA8; FFmpeg only encodes/muxes. `spawn_mp4` (video only) and `spawn_mp4_with_audio` (optional AAC 192k audio track, `-shortest`) cover H.264/AAC MP4; the CLI exposes `--audio PATH`. No other video/audio codec path is wrapped. |
| Text/font loading, outlines, measurement | `truetype.blood`, `embedded_fonts.blood`, `raster.blood` | Partial | Pure-Blood sfnt parser: Unicode cmap format 4 (BMP), hmtx advances, simple and XY/affine composite contours, quadratic SVG paths. Bundled six SIL OFL 1.1 TTFs in `assets/fonts/`: DM Sans Regular/Medium/Bold and JetBrains Mono Regular/Medium/Bold, embedded as hex in `embedded_fonts.blood` (`bundled_font_bytes(i)` and `bundled_fonts()`). Implements GSUB `liga` ligature substitution, GPOS PairPos format 1 + format 2 class kerning, per-glyph fallback across registered faces (ligatures never cross a fallback boundary), letter spacing, style selection via `FontRegistry.resolve_styled(weight, italic)`, and font-weight/font-style/letter-spacing reading in SVG `<text>` lowering. Still missing: complex shaping (Arabic/Indic/RTL), mark positioning, bidi, vertical text, GPOS marks, wrapping, spans, synthetic weight/italic, hinting and fvar axes. Point-matched composite components skipped. Public API additions: `shape`, `measure_styled`, `text_path_styled`, `resolve_styled`, `alias_at`, `ShapedText`, `ShapedGlyph`. |
| Text rasterization | `raster.blood` + upstream Blood `svg` | Done | `<text>` lowered to filled quadratic SVG paths and anti-aliased by `svg.render` in-process. Supports baseline/anchor, RGBA fill, opacity, fill-opacity, transforms, stroke passthrough. Legacy `render_surface_bitmap` remains an explicit 8x8 monospaced fallback (`font-size/12` cell, advance 8*cell); it is not used when vector fonts load. |
| Styled HTML/CSS inside SVG | - | Not started | Upstream supports a larger HTML/CSS authoring surface. |
| SVG output for browser inspection | `markup.blood` | Done | `to_markup()` emits original `<text>` content and attrs for browser preview (browser fonts may differ). Native raster uses the embedded vector fonts; `FontFace.text_path` exposes the same outlines for custom SVG. |
| Geom raster limits inherited from Blood `svg` | `vendor/svg`, `markup.blood` | Known boundary | Radial gradients are supported: `vendor/svg/gradient.blood` handles cx/cy/r, focal fx/fy/fr, spreadMethod pad/reflect/repeat, gradientTransform, objectBoundingBox and userSpaceOnUse; ffrblood exposes `RadialStop`, `RadialGradient`, `SvgDocument.radial_gradient`, `add_radial_gradient`, `SvgNode.with_radial_fill`, serialized into `<defs>`. Still missing: dash arrays/offsets, clip paths, masks, patterns, filters, CSS stylesheets, native fonts/text, markers or raster images inside SVG. Supported: paths, basic shapes, transforms, fills/strokes, linear and radial gradients, opacity and use/defs. |
| Pixel-exact tiny-skia parity (anti-aliasing, gamma, premultiply rounding) | - | Not claimed | The port uses Blood `svg`'s own analytic AA. Rendering is deterministic native output, not a bit-for-bit tiny-skia clone. |

## Audio, captions and media

| Upstream | Blood file | Status | Notes |
|---|---|---|---|
| `audio_data::AudioData` + WAV decode/encode, gain/mix/concat/fade/normalize/trim/slice | `audio_data.blood` | Done | `AudioData { sample_rate, channels, samples: Vec<f32> }`, `AudioError`, `decode_wav`, `encode_wav`, `frames`, `duration_seconds`, `is_empty`, `peak`, `gain`, `gain_db`, `mono`, `slice_seconds`, `trim_silence`, `concat`, `mix`, `normalize`, `rms_overall`, `rms_at`, `fade_in`, `fade_out`. WAV PCM 8/16/24/32-bit and float32, with RIFF chunk skipping. Not implemented: mp3/aac/ogg/flac decoding (delegated to external FFmpeg) and container probing beyond WAV/MP4 headers. |
| `audio_map` (audio-reactive amplitude mapping) | `audio_data.blood` (`AudioMap`) | Done (native API) | `AudioMap.new(audio)`, `amplitude_at(seconds, window_seconds)`, `value_at(...)`, `map_range(min_out, max_out)`, `samples_per_frame(fps)`. Native port extension: no Rust `AudioMap` type is reproduced verbatim. |
| `audio_window_functions` | `audio_window_functions.blood` | Done | `hann`, `hamming`, `blackman`, `bartlett`, `rectangular`, `sine`, `apply_window`. |
| `audio_analysis` | `audio_analysis.blood` | Partial | Radix-2 `fft`/`fft_complex`, `magnitude_spectrum`, `peak_frequency`, `zero_crossing_rate`, `rms`, `peak`, `to_dbfs`, `loudness_rms_dbfs`, `envelope`, `channel_rms`, `spectrum_at`. Loudness is RMS-based, **not** EBU R128/LUFS loudness measurement. |
| `audio_effects` | `audio_effects.blood` | Partial | `lowpass`, `highpass`, `echo`, `tremolo`, `compressor`, `bitcrush`, `distortion`, `resample_linear`, `hard_clip`. Not implemented: convolution/reverb, pitch shift, time-stretch, true loudness normalization. |
| `webvtt-parser` crate (captions parsing) | `webvtt.blood` | Done (native API) | Native Blood WebVTT parser replacing the upstream crate: `VttCue`, `VttSettings`, `VttStyle`, `VttWord`, `VttError`, `parse_vtt`, `parse_timestamp`, `format_timestamp`, `cue_at`, `cues_between`, `cue_words`, `parse_cue_text`, `extract_vtt_styles`, `strip_vtt_tags`. Handles BOM/CRLF, skips `NOTE`/`STYLE`/`REGION` blocks, cue settings and inline styles/timestamps. |
| Captions component and modes (Highlight, Word, Reveal, Karaoke) | `captions.blood` | Done (native API) | `CaptionMode { Highlight, Word, Reveal, Karaoke }` and a `Captions` builder (`new`, `with_mode`, `with_position`, `with_colors`, `with_font`, `with_anchor`, `with_padding`, `with_line_gap`, `with_box_radius`, `frame(seconds, width, height) -> SvgDocument`). Layout is a native port extension, not a style-for-pixel clone of upstream. |
| `clip`, media-backed scenes, playback speed/reverse/looping, audio/video duration probing (`FromAudio`, `FromVideo`) | `clip.blood`, `media_probe.blood` | Partial | `Clip` trim/speed/reverse/loop timing: `source_time_at`, `is_visible_at`, `visible_interval`, `to_duration`, `from_probed`; plus `VisibleInterval`, `text_visible_interval`, `probe_duration`. `media_probe.blood` probes WAV/RIFF and ISOBMFF (`moov`/`mvhd`) headers in pure Blood (`probe_wav_bytes`, `probe_mp4_bytes`, `probe_file`) with an optional `probe_with_ffprobe` fallback. Media-backed scene rendering, actual frame decoding and full upstream `FromAudio`/`FromVideo` duration resolution are not ported end to end. |

## Upstream workspace surfaces not yet ported

These modules/crates are real parts of upstream and are **not** silently claimed as covered:

- Rich font parity beyond the core: complex shaping (Arabic/Indic/RTL), bidi, vertical text,
  mark positioning/GPOS marks, variable/color/bitmap-only fonts, Type1/CFF/WOFF containers,
  hinting instructions, line wrapping/fitting, ellipsis, spans and synthetic weight/italic.
  The six bundled TrueType faces cover regular/medium/bold weights selected from registered
  faces, without synthetic styling.
- Lottie import, shaders, 3D transforms, motion blur, particle/special effects, diagnostics UI.
- GPU Skia renderer, Media Foundation/media provider, image and video decoding (media probing
  reads WAV/RIFF and ISOBMFF headers only; pixels are not decoded).
- EBU R128/LUFS loudness measurement and normalization (the port ships RMS-based loudness only).
- Non-WAV audio decoding: mp3/aac/ogg/flac and other containers remain external FFmpeg work.
- The desktop editor/engine, live reload, project format, media provider macros such as
  `include_media_dir!`, and the upstream Rust CLI's full command tree.

## Native API mapping

| Upstream Rust | Blood port |
|---|---|
| `Color::hex("#ff00ff80")` | `Color.hex("#ff00ff80")` |
| `Color { r, g, b, a }` | `Color { r, g, b, a }` |
| `Transform { translate_x, ..Default::default() }` | `Transform { translate_x, ..Transform {} }` |
| `Transform::translate(x, y)` | `Transform.translate(x, y)` |
| `Transform::rotate(angle)` | `Transform.rotate(angle)` or `rotate_about(angle, ox, oy)` |
| `Transform::scale(f)` / `Scale::from((x,y))` | `Transform.scale(f)` / `scale_xy(x, y)` |
| `Transform::skew(x,y)` | `Transform.skew(x,y)` |
| `format!("{transform}")` in SVG attr | `transform.to_svg_string()` |
| `Easing::CubicBezier(x1,y1,x2,y2)` | `Easing.CubicBezier { x1, y1, x2, y2 }` |
| `Easing::Spring { .. }` | `Easing.Spring { mass, stiffness, damping }` |
| `Easing::Linear` / `EaseIn` / `EaseOut` / `EaseInOut` | same variant names on `Easing` |
| `KeyFramesAnimation::new(vec![KeyFrame { .. }])` | `Track.new(mut vec_of_Keyframe_new(...))` |
| `frame.animate(&timeline)` | `color_at(track, frame.seconds())`, `transform_at(...)`, `f64_at(...)` |
| `frame.seconds()` | `frame.seconds()` |
| `Duration::Seconds(x).to_frames(fps, audio)` | `Duration.seconds(x).to_frames(fps, audio_auto_frames)` |
| `TimelineIndex::resolve_range` | `TimelineIndex.resolve_range(spec)` |
| SVG macro markup | `SvgDocument.new(w,h).add(SvgNode...)` |
| Embed font bytes / register family | `bundled_fonts()?`, `FontRegistry.new().add("Alias", move ttf_bytes)?` |
| Measure / fit single-line text | `FontRegistry.measure(registry, family, text, px)`, `text_path(...)`; styled: `shape(...)`, `measure_styled(...)`, `text_path_styled(...)`, `resolve_styled(...)` |
| `AudioData::from_wav(bytes)` / WAV decode | `decode_wav(bytes) -> Result<AudioData, AudioError>`; `encode_wav(audio)` |
| `AudioMap::new(audio)` + amplitude sampling | `AudioMap.new(audio)`, `m.amplitude_at(seconds, window)`, `m.value_at(...)`, `m.map_range(min, max)` |
| `webvtt_parser::parse(bytes)` | `parse_vtt(source) -> Result<Vec<VttCue>, VttError>`, `cue_at`, `cues_between`, `parse_timestamp` |
| Captions component render | `Captions.new(cues).with_mode(...).frame(seconds, width, height)` -> `SvgDocument` |
| `Clip` timing / media-backed scene offset | `Clip.new(dur).trim(a, b).with_speed(s).reverse()`, `c.source_time_at(out_seconds)` |

## Build and runtime evidence

Evidence recorded during local validation (Blood `0.0.22`, Windows, 24 Dec 2026). Generated
outputs and reports live in `out/` on the development machine; `out/`, `.blood/`, and binaries
are intentionally excluded from the published Git package. All final artifacts come from the
rebuilt vector-enabled `ffrblood` 0.2.0 binary:

- `blood check`: `ok: check`.
- `blood test`: **73 passing cases, 0 failures** (`blood check`: `ok: check`).
  Coverage includes numeric edge vectors, track/runtime semantics, timeline resolution, XML
  escaping, geometry pixels, radial gradient raster behavior (`radial_tests.blood`: smooth alpha
  falloff, objectBoundingBox ellipse mapping, focal point and repeated spread), GPOS PairPos
  format 1/2 kerning, GSUB `liga` ligatures, letter spacing, per-glyph cross-face fallback and
  SVG `<text>` style lowering (`typography_tests.blood`), vector text
  coverage/antialiasing/anchor positioning, clipped long lines, legacy bitmap fallback, font
  registry lookup, bundled-font decoding/composite accented glyphs, RGB8 PNG, RGBA8 PNG with
  partial alpha, and a small full hello-world frame. New audio/captions/clip suites:
  - `audio_tests.blood` (15): WAV PCM 8/16/24/32 + float32 decode/encode round trips, RIFF chunk
    skipping, `AudioError` paths, `frames`/`duration_seconds`, gain/gain_db, mono downmix,
    `slice_seconds`, `trim_silence`, `concat`, `mix`, `peak`, `normalize`, `rms_overall`/`rms_at`,
    `fade_in`/`fade_out`, and `AudioMap` amplitude/value/range/frame mapping.
  - `audio_effects_tests.blood` (8): lowpass/highpass attenuation, echo tails, tremolo depth,
    compressor ratio, bitcrush quantization, distortion drive, `resample_linear` rate change,
    `hard_clip` ceiling, plus window-function and FFT/magnitude/dBFS analysis checks.
  - `webvtt_tests.blood` (7): BOM/CRLF handling, `NOTE`/`STYLE`/`REGION` skipping, cue settings,
    timestamp parse/format, inline style/timestamp extraction, `cue_at`/`cues_between`,
    `cue_words`, `parse_cue_text` and `strip_vtt_tags`.
  - `clip_tests.blood` (10): trim/speed/reverse/looping timing via `source_time_at`,
    `is_visible_at`, `visible_interval`, `to_duration`, `from_probed`, `text_visible_interval`,
    and WAV/MP4 header probing (`probe_wav_bytes`, `probe_mp4_bytes`, `probe_file`, `probe_duration`).
- `blood build`: `ok: built ffrblood.main -> ffrblood.exe` (final `ffrblood` 0.2.0 binary
  **2,453,504 bytes**, release build, timestamp 24 Dec 2026 16:42:49). The embedded vector fonts
  add about 399 KB over the earlier 2,054,656-byte bitmap-only binary.
- CLI validation (pre-font build, unchanged option parser): odd canvas, zero fps, unknown
  option, unknown command and malformed integer each print a plain error and exit 2 without
  producing an output file.
- `blood lint`: exits 0, **0 warnings**, 22 advisory findings (full report in
  `out/lint-report.txt`), with `blood-lint.json` allowing `unwired_export` only. Own-code advice
  is limited to the deliberate 80-byte `Copy` on `Transform` and `Track.new` cloning keyframe
  fields for Blood's borrow checker; the rest is inside pinned `svg`/`image` packages plus their
  dependency types.
- **Font parser differential:** the local `out/font-parity.txt` records a development-only comparison
  against independent **fontTools 4.68.0** on the earlier two bundled faces (DM Sans Medium +
  JetBrains Mono Regular). It decoded both font files in pure Blood and fontTools decomposed the
  same binaries. All **65,536 BMP cmap lookups per font** (131,072 total), all **1,592
  horizontal advances**, all **1,592 glyphs / 3,291 contours / 42,571 on/off-curve points**
  matched with **zero mismatches**. The set includes 978 simple glyphs,
  606 composites and 8 empty glyphs. This validates the native sfnt/cmap/hmtx/glyf parser and
  composite decomposition; fontTools is not a build or runtime dependency.
- CLI `still`: four in-process stills together took 0.970 s wall time, no external process.
  `poster.png` (frame 60, 1920x1080) is 41,139 bytes, RGB8 color type 2, non-interlaced;
  `frame0.png` 12,126 bytes and `frame60.png` 12,618 bytes are 640x360 RGB8; `frame60.svg` is
  markup with original `<text>` elements. The translucent raster test emits PNG color type 6
  (RGBA8) with alpha 128 preserved through the in-memory BMP bridge.
- Native `poster.png` text check: every non-background pixel in the heading band is inside
  `x[109,875] y[192,301]` (29,674 painted pixels, "Hello world" in real DM Sans outlines), and
  the counter band inside `x[104,1603] y[382,451]` (21,062 painted pixels, JetBrains Mono,
  `#3b5563`). Both are strictly inside the canvas; the 150 px heading has solid interior and
  antialiased edge coverage. Visual inspection of `poster.png` and `contact-sheet.png` confirms
  shaped glyphs, correct accents/dots/counters and correct frame counters 60 / 2.00.
- CLI `render`: the final binary rendered the canonical 1920x1080, 30 fps, 30 s `HelloWorld`
  to `out/hello-world.mp4` (965,124 bytes) in **26.38 s** wall time on the check machine
  (`out/render.log`), versus 33.49 s for the older bitmap build. Fonts are parsed once and
  vector paths are reused per frame.
- `ffprobe -count_frames`: H.264 High, `yuv420p`, 1920x1080, `r_frame_rate=30/1`,
  `avg_frame_rate=30/1`, `nb_frames=900`, `nb_read_frames=900`, stream and container duration
  `30.000000` s, video bitrate 254,429 bit/s. Only stream index 0 exists and its type is
  `video` (no audio). Probe in `out/ffprobe.json`.
- `ffmpeg -v error -i out/hello-world.mp4 -f null -`: exit 0, zero diagnostic bytes. Decoded
  frames at 0, 1, 2, 4, 5, 6, 10, 15, 20, 25 and 29.97 s were checked as raw RGBA (tolerance
  log in `out/pixel-checks.txt`).
- Decoded H.264 blue-square bounds matched the ported keyframe math within one edge pixel:
  frame 0 `[400..599]x[400..599]`, frame 30 `[500..699]x[640..839]`, frame 60
  `[600..799]x[880..1079]`, frame 120 `[876..1074]x[440..639]` (expected x starts at 875),
  frame 180 `[1150..1349]x[0..199]`, then final hold `[1710..1909]x[880..1079]` for frames
  300, 450, 600, 750 and 899. Corner RGB samples at authored color key times were within
  2/255 per channel after H.264 YUV conversion.
- `contact-sheet.png` is a new 2400x540 RGB sheet of H.264-decoded frames 0, 30, 60, 120, 180,
  300, 450, 600, 750, 899 in a 5x2 grid. `out/SHA256SUMS.txt` records checksums of the final
  artifacts and `out/pixel-checks.txt` records the independent decode/pixel checks.

Tests validate cores and pipeline paths. They are not an exhaustive differential suite against
the Rust implementation, and the MP4 bitstream/container are FFmpeg's, not a Blood codec.
