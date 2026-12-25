# ffrblood

Native [Blood](https://github.com/anomalyco/blood) port of the deterministic authoring core of
[`dmtrkovalenko/fframes`](https://github.com/dmtrkovalenko/fframes) v1.5.0: colors, timeline math,
easing and springs, keyframe tracks, affine transforms, SVG tree authoring, CPU rasterization
with real TrueType outlines, PNG stills, and H.264/MP4 video output, plus native WAV audio
decoding/DSP, WebVTT caption parsing and caption rendering, and media clip timing/probing. First
published as `fframes` at `v0.1.0`; renamed to `ffrblood` in `v0.2.0`.

**ffrblood is first a rendering library** for Blood projects (`blood pkg add ...` and call the
modules directly), and it also ships a **standalone `ffrblood` CLI** built from `main.blood`
(`render`, `still`, `info`, `help`) so the renderer can be used on its own without writing code.
A prebuilt Windows `ffrblood.exe` is attached to each GitHub release.

The package is ordinary zero-`unsafe`, pure-Blood source. It does not wrap Rust `fframes`, does
not use FFI, and does not call C for rendering. `ffmpeg` is optional and is spawned only as a
codec/muxer for video: frames are rendered and animated in Blood and streamed to it as raw RGBA.

This is an honest **working port slice**, not a claim that every crate in the upstream Cargo
workspace has been ported. See [`PORTING.md`](PORTING.md) for the module-by-module matrix.

## What is here

| File | Role |
|---|---|
| `color.blood` | `Color`, upstream hex rules, numeric constructor, SVG strings, animation, source-over blend |
| `time.blood` | `seconds_to_frames` f32-noise snapping, `Duration` arithmetic, named timeline ranges, `TimeSpec` resolution |
| `easing.blood` | `Easing`, cubic-bezier presets and inversion, damped springs, `Runtime` |
| `animation.blood` | `Frame`, `Keyframe<T>`, gap-filled `Track<T>`, typed evaluators, one-shot runtime helpers |
| `transform.blood` | `Transform`, `Rotate`, `Scale`, SVG transform strings, affine `Matrix`, interpolation |
| `markup.blood` | Recursive `SvgNode` / `SvgDocument` builders, XML escaping, SVG serializer, native radial gradients (`RadialStop`, `RadialGradient`) serialized into `<defs>` |
| `font8x8.blood` | Embedded public-domain 8x8 bitmap glyph table, retained only for explicit legacy fallback rendering |
| `truetype.blood` | Pure-Blood sfnt/TrueType parser: format-4 `cmap`, `hmtx` advances, simple contours, composite XY/transform components, quadratic SVG path emission, GSUB `liga` ligatures, GPOS kerning, per-glyph fallback, styled `FontRegistry` shaping |
| `embedded_fonts.blood` | Hex-embedded OFL fonts: six faces (DM Sans Regular/Medium/Bold and JetBrains Mono Regular/Medium/Bold), decoded in memory by `bundled_fonts()` |
| `raster.blood` | Pure-Blood `svg` rasterization of geometry **and vector TrueType text** (honors `font-weight`, `font-style`, `letter-spacing`), PNG encoding through `image`; legacy bitmap fallback |
| `video.blood` | Streaming raw RGBA into an FFmpeg child process for H.264 MP4: `spawn_mp4` and `spawn_mp4_with_audio` (optional AAC 192k audio track) |
| `audio_data.blood` | `AudioData` (interleaved f32 samples), native RIFF/WAVE `decode_wav` / `encode_wav`, gain, mono, trimming, slicing, concat/mix, normalize, RMS, fades, and `AudioMap` amplitude-to-value sampling for reactive animation |
| `audio_window_functions.blood` | Analysis windows: `hann`, `hamming`, `blackman`, `bartlett`, `rectangular`, `sine`, `apply_window` |
| `audio_analysis.blood` | Radix-2 Cooley-Tukey `fft` / `fft_complex`, `magnitude_spectrum`, `peak_frequency`, `zero_crossing_rate`, RMS/peak, dBFS, `envelope`, `channel_rms`, `spectrum_at` |
| `audio_effects.blood` | `lowpass`, `highpass`, `echo`, `tremolo`, `compressor`, `bitcrush`, `distortion`, `resample_linear`, `hard_clip` |
| `webvtt.blood` | Native WebVTT parser: `parse_vtt`, `parse_timestamp`, `format_timestamp`, `cue_at`, `cues_between`, `cue_words`, `parse_cue_text`, `extract_vtt_styles`, `strip_vtt_tags` (`VttCue`, `VttSettings`, `VttStyle`, `VttWord`, `VttError`) |
| `captions.blood` | `Captions` builder with `Highlight`, `Word`, `Reveal` and `Karaoke` modes; `Captions.frame(seconds, width, height)` emits an `SvgDocument` |
| `media_probe.blood` | Pure-Blood WAV/RIFF and ISOBMFF header probing (`probe_wav_bytes`, `probe_mp4_bytes`, `probe_file`) with optional `probe_with_ffprobe` fallback; `MediaInfo`, `ProbeError` |
| `clip.blood` | Media clip timing: `Clip` (`new`, `trim`, `with_speed`, `reverse`, `looping`, `source_time_at`, `is_visible_at`, `visible_interval`, `to_duration`, `from_probed`), `VisibleInterval`, `text_visible_interval`, `probe_duration` |
| `demo.blood` | Upstream `examples/hello-world` rebuilt as a resolution-independent `HelloWorld` scene |
| `main.blood` | `ffrblood` CLI: `render`, `still`, `info`, `help` |
| `workspace.blood` | Workspace file wiring the local `vendor/svg` fork into the build |
| `vendor/svg/` | Local fork of the Blood `svg` package with native radial gradient rasterization |
| `*_tests.blood` | Native Blood conformance and integration tests, including `radial_tests.blood`, `typography_tests.blood`, `audio_tests.blood`, `audio_effects_tests.blood`, `webvtt_tests.blood` and `clip_tests.blood` |
| `assets/fonts/` | Original TTF binaries and SIL OFL 1.1 license texts for all six embedded faces |

Dependencies: `svg` comes from the local vendored fork at `vendor/svg` (wired through
`workspace.blood` and `package.blood`), which is upstream Blood `svg` plus native radial gradient
support. `color`, `xml` and `image` remain pinned upstream Blood packages in `package.lock`
(`image` revision `0d07ddcf89721ce27cff19f8a346029fc0f28937`).

## Requirements

- Blood `0.0.22` on `PATH` (run `blood --help` to check the active toolchain).
- FFmpeg only for `render` / MP4 output. Still rendering and all unit tests are in-process.
- Windows was used for the checked build. No Windows-only calls are made by package code.

## CLI

```powershell
blood build
.\ffrblood.exe info
.\ffrblood.exe render --width 640 --height 360 --fps 30 --seconds 4 --output out\hello.mp4
.\ffrblood.exe render --seconds 4 --audio soundtrack.wav --output out\scored.mp4
.\ffrblood.exe still --frame 45 --width 1280 --height 720 --output out\frame.png
.\ffrblood.exe still --output out\poster.svg
```

The built binary location is printed by `blood build`; use `-o ffrblood.exe` if your toolchain
places it elsewhere.

`render` options: `--width`, `--height` (even, 2..32768), `--fps`, `--seconds`, `--slug`,
`--crf` (0..51), `--preset`, `-o/--output`, and `--audio PATH` to mux an external audio file
(WAV or any FFmpeg-readable track, probed first for a usable duration). Unknown flags, missing
values and invalid numbers return exit status 2 with a message.

`still` accepts the canvas/fps/slug options plus `--frame N` or `--at SECONDS`. An output ending
in `.svg` writes portable markup without rasterizing; otherwise a PNG is written (RGB8 when
opaque, RGBA8 when translucent). PNG stills never start an external process.

The CLI's `render`/`still` currently render the built-in reference film. A custom film is written
as Blood code against the library API below, then compiled into your own entry point.

Output format: MP4, H.264 (`libx264`), `yuv420p`, fast-start metadata, no audio stream unless
`--audio` is given (then AAC 192k, trimmed to the video with `-shortest`). Raw frames are fed on
stdin; no temporary PNG sequence or shell command is involved.

## Library

Blood's package manager has no central upload registry. This package is published as a tagged
public Git repository, which is how `blood pkg add` consumes external packages. The manifest
package name and the GitHub repository are both `ffrblood`, so no `--name` override is needed.

The bundled CLI declares `Clock`, `Env`, `Fs`, `Process`, and `Stdio`; a consumer must approve
those direct-dependency capabilities. It must also approve the transitive `image` filesystem
capability through a grant. Put this in the consumer's `package.blood` first:

```blood
Package {
    name: "my_app"
    version: "0.3.0"
    entry: "my_app.main"
    grants: [Grant { via: ["ffrblood", "image"], caps: [.Fs] }]
}
```

Then add the pinned release tag from PowerShell:

```powershell
blood pkg add github:yadieldanger/ffrblood@v0.3.0 --caps Clock,Env,Fs,Process,Stdio
blood pkg why ffrblood
```

The running Blood `0.0.22` toolchain was used to verify this consumer flow. The package declares
`image` as a pinned `.Blood` dependency and `svg` as a `.Path` dependency on the local
`vendor/svg` fork. No font download or system font lookup is needed.

There are no imports inside the package: every top-level file is in namespace `ffrblood`, so its
public definitions are directly available there. In a consumer package, depend on this Git package
and qualify its API with the `ffrblood` namespace. The example below shows names as they appear
inside this package. A consumer calls `ffrblood.Color.hex(...)`, `ffrblood.SvgDocument.new(...)`,
`ffrblood.render_surface(...)`, and so on. You can also copy the package source into a larger Blood
workspace instead of consuming it as a dependency.

```blood
// Color tracks interpolate in f64 before truncating back to bytes.
let keys: Vec<Keyframe<Color>> = Vec.new()
keys.push(Keyframe.new(Color.hex("#ffffff"), Color.hex("#fef3c7"), Easing.EaseInOut).at(0.0f32).lasting(2.0f32))
let background = Track.new(mut keys)
let now: f32 = 0.75f32
let bg: Color = color_at(background, now)

// Shapes are immutable-value builders; add consumes and returns the document.
let doc = SvgDocument.new(640u64, 360u64).background(bg)
    .add(SvgNode.circle(320.0f64, 180.0f64, 80.0f64, Color.hex("#2563eb")).with_opacity(0.9f32))
    .add(SvgNode.text(320.0f64, 300.0f64, "native blood", 42.0f64, Color.white()).with_attr("text-anchor", "middle"))

let surface = render_surface(doc)?       // svg.Surface, straight RGBA8
let png = encode_png(surface)?           // compressed PNG bytes
```

Line primitives: `SvgNode.rect`, `rounded_rect`, `circle`, `ellipse`, `line`, `polygon`,
`polyline`, `path`, `outline`, `text`, `group`. Modifiers: `with_attr`, `with_attrs`,
`with_fill`, `with_stroke`, `with_stroke_opacity`, `with_opacity`, `with_transform`,
`with_transform_text`, `with_id`, `bold`, `with_child`, `with_text`. `SvgDocument.to_markup()`
returns XML; `to_raster_xml()` omits text for the geometry rasterizer.

Keyframes:

```blood
let ks: Vec<Keyframe<Transform>> = Vec.new()
ks.push(Keyframe.new(Transform.translate(0.0f64, 0.0f64), Transform.translate(200.0f64, 0.0f64), Easing.Linear).at(0.0f32).lasting(2.0f32))
ks.push(Keyframe.new(Transform.translate(200.0f64, 0.0f64), Transform.translate(200.0f64, 80.0f64), Easing.Spring { mass: 1.0f32, stiffness: 120.0f32, damping: 14.0f32 }).at(3.0f32))
let motion = Track.new(mut ks)
let where: Transform = transform_at(motion, 2.5f32)
```

`.ending_at(seconds)` is absolute; `.lasting(duration)` stores `end = start + duration`.
`Track.new` sorts in place and takes `mut`. Evaluators are `f32_at`, `f64_at`, `color_at`,
`transform_at` and their `_at_loop` counterparts for f64/Color/Transform.

Rendering API: `render_surface(doc) -> svg.Surface fails { svg.Error }` (builds the bundled
registry for that call), `render_surface_with_fonts(doc, fonts)` (reuses a registry across
frames), `render_surface_bitmap(doc)` (explicit legacy 8x8 fallback), `encode_png(surface) ->
Vec<u8> fails { image.Error }`, `surface_to_bmp(surface) -> Vec<u8>`, `spawn_mp4(...)`,
`spawn_mp4_with_audio(..., audio_path)`, `write_frame(...)`, `finish_encoding(...)`,
`abort_encoding(...)`.

### Vector text and fonts

```blood
let fonts = bundled_fonts()?                    // parses all six faces once; no filesystem needed
let width: f64 = fonts.measure("DM Sans", "Hello world", 150.0f64)
let outline: str = fonts.text_path("JetBrains Mono", "frame 60", 1450.0f64, 440.0f64, 74.0f64, "end")

let bytes = std.sys.Fs.read("MyFont.ttf")?          // raw TTF/OTF-TrueType bytes
let custom = FontRegistry.new().add("Custom", move bytes)?  // parse once, reuse across frames
let doc = SvgDocument.new(1920u64, 1080u64).background(Color.white())
    .add(SvgNode.text(99.0f64, 300.0f64, "Hello world", 150.0f64, Color.black())
        .with_attr("font-family", "DM Sans"))
let still = render_surface_with_fonts(doc, fonts)?  // reuse `fonts` for every frame
```

`bundled_fonts() -> Result<FontRegistry, FontError>` registers all six embedded faces under two
aliases: "DM Sans" (Regular, Medium, Bold at face indices 0, 1, 2) and "JetBrains Mono"
(Regular, Medium, Bold at face indices 3, 4, 5). `FontRegistry.add(registry, alias, bytes)`
parses arbitrary raw TrueType bytes (`Vec<u8>`) and returns a new registry. `find` is exact
ASCII-case-insensitive matching; `resolve` maps unknown monospaced names (`monospace`,
`Courier New`, `Consolas`) to the first alias containing "mono", otherwise to the first face;
`alias_at(index)` returns the alias registered for a face index.

`FontRegistry.resolve_styled(family, weight, italic)` picks the nearest weight
(400 -> Regular, 500 -> Medium, 700 -> Bold); requesting italic without an italic face still
returns the best upright face. `shape(family, text, font_size, weight, italic, letter_spacing)`
produces shaped glyph runs with GSUB `liga` ligatures (e.g. `fi`, `fl`, `ffi` in DM Sans), GPOS
kerning (PairPos formats 1 and 2), per-glyph fallback across registered faces when the primary
face lacks a codepoint (ligature runs never merge across a fallback face boundary), and
letter-spacing. `measure_styled` returns the shaped advance width, and `text_path_styled` emits
the shaped absolute quadratic path.

`FontFace` accessors: `units_per_em`, `glyph_count`, `ascent`, `descent`, `line_gap`,
`glyph_index(cp)`, `advance_units(gid)`, `advance_px`, `glyph_contours`, `glyph_path`,
`measure`, `text_path`, plus `substitute_ligatures` and `kerning_units`. All parsing, outline
extraction, shaping and placement are pure Blood.

Font bytes and outlines come from the TTF files in `assets/fonts/`: DM Sans Regular/Medium/Bold
(Medium: ascent 992, descent -310 design units) and JetBrains Mono Regular/Medium/Bold
(Regular: ascent 1020, descent -300). All six are SIL Open Font License 1.1; license texts are
shipped in `assets/fonts/`. The binaries are embedded as hex constants so rendering is
self-contained and deterministic, and `assets/fonts/` keeps the original files for audit.

The reference film:

```blood
let film = HelloWorld.new("world")
let frame = Frame.new(30u64, 30u64)       // one second in
let doc = film.frame(frame, 640u64, 360u64)
```

## Rendering pipeline

1. Blood animation code produces geometry with `SvgNode` / `SvgDocument`, including `<text>`.
2. `render_surface_with_fonts` lowers each `<text>` node to a filled SVG `<path>`: the styled
   shaper selects a face from `font-weight`/`font-style`, maps Unicode scalars through the
   font's cmap format 4 (falling back per glyph across registered faces), applies GSUB `liga`
   ligatures and GPOS `kern` pair kerning, adds `hmtx` advances plus `letter-spacing`, and
   converts TrueType quadratic contours into absolute `M/L/Q/Z` commands. Baseline `y`,
   `font-size`, `text-anchor` (`start`/`middle`/`end`), RGBA fill, `opacity`, `fill-opacity`,
   `transform`, stroke passthrough and `fill-rule` are honored. Nested groups are lowered
   recursively.
3. `svg.render` from the vendored `vendor/svg` fork rasterizes those outlines together
   with rects, circles, paths, transforms, linear gradients, native radial gradients and
   strokes. It computes coverage and emits straight RGBA8, so vector text gets analytic
   anti-aliasing rather than upscaled cells. The CLI builds `bundled_fonts()` once and reuses
   it for every frame. The whole pipeline is in-process and needs no OS font lookup,
   FreeType, HarfBuzz, or font files at runtime.
4. Stills become an in-memory 32-bit BI_BITFIELDS BMP accepted by upstream Blood `image.decode`,
   then `image.png_encode` compresses the surface. (`image.Image` fields are private, so this
   pure-Blood bridge avoids constructing one directly.) RGB8 is emitted when opaque; RGBA8 with
   straight alpha when translucent.
5. Video: the straight RGBA pixel vector is written directly to FFmpeg's `pipe:0`; FFmpeg only
   performs H.264 encoding and MP4 muxing. No temporary PNG sequence or shell is involved.
   With `spawn_mp4_with_audio` (or the CLI `--audio` flag) the same child process also takes an
   audio file as input 1 and muxes it as AAC 192k, trimmed to the video length with `-shortest`.

The optional legacy path, `render_surface_bitmap(doc)`, keeps the previous embedded 8x8 bitmap
overlay for callers needing no OpenType outlines. `render_surface` falls back to it only if
the embedded vector fonts fail to parse. `SvgNode.text` now defaults to `font-family="DM Sans"`.

### Typography coverage and limits

- Supported: single-line horizontal text; BMP Unicode scalars covered by the font's cmap;
  GSUB `liga` ligature substitution, GPOS kerning (PairPos formats 1 and 2), per-glyph
  fallback across registered faces, letter-spacing, and weight/style face selection through
  `resolve_styled` (400/500/700 nearest weight; italic requests without an italic face return
  the best upright face). `font-weight`, `font-style` and `letter-spacing` on `<text>` nodes
  are honored by raster text lowering.
- Not ported: complex shaping (Arabic, Indic, RTL reordering), combining-mark positioning,
  bidi, vertical text, letter-spacing-aware wrapping/line breaking, span runs, italic
  synthesis, hinting, and weight-variation (fvar) axes.
- TrueType outlines support simple contours, composites with XY offsets and affine scale /
  x-y-scale / 2x2 components, and consecutive off-curve implied points. Components attached
  by point matching or compound point indices are skipped because their anchor placement is
  not resolved. Component recursion is capped at depth 16. Hinting bytecode is ignored.
- Supported TrueType container: sfnt `0x00010000` / `true` with Unicode cmap format 4
  (BMP); no TrueType Collections (`.ttc`), CFF/OpenType `.otf`, color tables, or variable
  axes. Unmapped codepoints map to glyph 0 as usual. Invalid/truncated fonts return
  `FontError.InvalidFont`.
- Layout convenience for wrapping, fitting, ellipsis, span runs and rich inline markup remains
  unported; captions are rendered by the separate `captions.blood` component. `text_path`
  produces an absolute path per line; `to_markup()`
  still emits original `<text>` elements for browsers, which may substitute their own fonts.
- Native radial gradients: `RadialStop`, `RadialGradient` (`new`, `with_focal`, `with_spread`,
  `in_user_space`, `with_transform`), `SvgDocument.radial_gradient(id, gradient)`,
  `SvgDocument.add_radial_gradient`, and `SvgNode.with_radial_fill(id)`. They serialize into
  `<defs>` in both `to_markup()` and `to_raster_xml()`.
- Raster limits inherited from the vendored `svg` fork: max 32768 px per side, 256 MiB RGBA
  cap; no dash arrays, clip paths, masks, patterns, filters, CSS stylesheets or SVG images.
  The vendored fork rasterizes radial gradients (pad/spread modes, focal point,
  `gradientTransform`); linear gradients, paths, shapes, strokes, transforms and opacity
  remain. Anti-aliasing is analytic CPU coverage, not bit-for-bit tiny-skia parity.

## Audio, captions and media clips

Audio decoding, analysis and effects are native Blood, with no WAV library or FFmpeg needed:

```blood
let bytes = std.sys.Fs.read("beat.wav")?
let audio = decode_wav(bytes)?                    // AudioData: interleaved f32 samples in -1..1
let map = AudioMap.new(audio).map_range(0.0f64, 80.0f64)
let pulse: f64 = map.value_at(1.25f64, 0.05f64)   // RMS amplitude over a 50 ms window
let doc = SvgDocument.new(640u64, 360u64).background(Color.hex("#0f172a"))
    .add(SvgNode.circle(320.0f64, 180.0f64, 40.0f64 + pulse, Color.hex("#2563eb")))

// Or build AudioData directly and write it back out as a WAV.
let tone = AudioData { sample_rate: 44100u32, channels: 1u16, samples: Vec.new() }
let wav_bytes: Vec<u8> = encode_wav(fade_in(tone, 0.25f32))
```

WebVTT cues parse natively and feed the `Captions` builder, whose `frame` returns a normal
`SvgDocument` for one instant:

```blood
let cues = parse_vtt(vtt_source)?                 // Vec<VttCue>, timestamps in milliseconds
let captions = Captions.new(cues)
    .with_mode(.Karaoke)
    .with_font("DM Sans", 42.0f64)
    .with_position(320.0f64, 300.0f64)
let frame_doc = captions.frame(1.5f64, 640u64, 360u64)
let png = encode_png(render_surface(frame_doc)?)?
```

Rendered video can carry a soundtrack: `render --audio soundtrack.wav` (or
`spawn_mp4_with_audio(...)` from library code) muxes AAC 192k alongside the H.264 stream.

Supporting helpers: `gain`, `gain_db`, `mono`, `slice_seconds`, `trim_silence`, `concat`, `mix`,
`normalize`, `rms_overall`, `rms_at`, `fade_in`, `fade_out`; FFT/spectrum and loudness helpers in
`audio_analysis.blood`; the effect chain functions in `audio_effects.blood`; `probe_file` /
`probe_with_ffprobe` for duration and stream info; and `Clip` for source-time remapping, speed,
reverse and looping when aligning media to timeline moments.

## Verification

Run the complete native suite and finish gate from the package directory:

```powershell
blood test
blood check
blood lint
```

Tests cover upstream numeric vectors and boundary cases for colors, frame rounding, transforms,
Bezier curves, spring/tween gaps, duration/timeline resolution, XML escaping, real pixel output
through the rasterizer, vector glyph coverage/anchors and legacy bitmap fallback, font registry
and composite-glyph decoding, radial gradients and their rasterization (`radial_tests.blood`),
shaping/kerning/ligatures/fallback/letter-spacing (`typography_tests.blood`), PNG signatures,
and the CLI demo's tracks. Audio coverage (`audio_tests.blood`, `audio_effects_tests.blood`) spans
WAV decode/encode across PCM and float32 formats, gain/mono/slicing/mixing/normalization, fades,
`AudioMap` amplitude sampling, window functions, FFT/spectrum and loudness analysis, and each
effect. `webvtt_tests.blood` covers WebVTT parsing, timestamps, settings, inline styling, word
timing and rendered captions in all four modes; `clip_tests.blood` covers clip trimming, speed,
reverse/loop mapping, visibility intervals and media probing. Counts and generated video evidence
are recorded in [`PORTING.md`](PORTING.md).

`blood-lint.json` allows only `unwired_export`. That rule is advisory noise for a library whose
public API is exercised by tests rather than by the demo binary's call graph. `blood lint` exits 0;
remaining findings are non-gating advice: `Track.new` clones keyframe fields under Blood's
borrow rules, and `Transform` is deliberately 80 bytes with `Copy` value semantics like upstream.
Upstream `svg`/`image` packages contribute their own advisory findings to the same report.

## Fidelity notes and deliberate differences

- Rust proc macros (`svgr!`, `timeline!`) cannot be invoked from Blood. The port replaces them
  with typed ordinary Blood builders and generic keyframe values, preserving the numeric behavior
  those macros feed into.
- Display of integral transform coordinates drops the trailing `.0` to match Rust `Display`.
- `Color.from_u32` replaces upstream's const `hex_num`. Malformed hex strings return opaque black
  instead of panicking on a bad nibble.
- `Color.to_svg_string()` is the port's name for upstream's `Display` output used in SVG attrs.
- Text renders real embedded vector outlines from the six bundled faces (DM Sans and
  JetBrains Mono in Regular/Medium/Bold), through pure-Blood parsing and the pure-Blood `svg`
  rasterizer. Text is no longer limited to the old 8x8 bitmap fallback. Kerning and `liga`
  ligature GSUB/GPOS are applied. Remaining typographic differences are explicit: no complex
  shaping (Arabic/Indic/RTL reordering), combining-mark positioning, bidi, vertical text,
  letter-spacing-aware wrapping/line breaking, span runs, italic synthesis, hinting, or
  weight-variation (fvar) axes; see the typography limits above.
- Audio, captions and media timing are native ports rather than upstream crate bindings. The
  Rust `hound`/`symphonia` audio decoding path, `webvtt-parser` crate and ffprobe-only probing are
  replaced by `audio_data.blood`, `webvtt.blood` and `media_probe.blood`; `probe_with_ffprobe`
  remains as an optional fallback. WebVTT parsing covers cues, settings, `STYLE`/`REGION`/`NOTE`
  blocks, inline tags and per-word timing, but not full CSS selector matching for cue styling.
- `fontTools` differential evidence for both fonts is recorded in the local `out/font-parity.txt`
  (generated during validation, not part of the published package):
  every cmap-format-4 lookup, advance, decoded contour point and on/off flag matched.

## License

The Blood port is MIT-licensed; see [`LICENSE`](LICENSE), which retains the upstream fframes
copyright notice. The bundled DM Sans and JetBrains Mono faces remain under SIL Open Font
License 1.1; their original TTF files and license texts are in `assets/fonts/`. The optional
legacy 8x8 bitmap table is public domain.
