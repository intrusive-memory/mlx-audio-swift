---
type: doc
updated: 2026-11-29
---

# Changelog

All notable changes to mlx-audio-swift are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.1] - 2026-11-29

### Changed

- **mlx-swift-lm floor raised 3.32.3 -> 3.33.0, mlx-swift floor 0.32.3 -> 0.33.0**: mlx-swift-lm 3.33.0 makes `makePromptCache(model:parameters:)` throwing (and requires mlx-swift 0.33). The three call sites in `CSMModel.swift` (`resetCaches()` and the decoder reset in the generation path) already use `try?`, because a nil cache is already handled there (`as? [KVCacheSimple]` optional properties); raising the floor guarantees no older, non-throwing version is resolved. v0.10.0 (floor 3.31.3) does not build against 3.33.0 without this.

## [0.10.0] - 2026-07-04

### Changed

- **swift-tokenizers upgraded 0.5.0 → 0.7.1 (typed-throws migration)**: the dependency now floats on `.upToNextMinor(from: "0.7.1")`. swift-tokenizers 0.6.0 converted the `Tokenizer` protocol to typed throws (`throws(TokenizerError)`); this release adopts and propagates that across every tokenizer call site (GLM-ASR, Qwen3-ASR + forced aligner, LlamaTTS, Marvis TTS, Qwen3, Qwen3-TTS, Soprano). **This is a source-breaking change for consumers** that catch errors from the tokenizer-facing APIs — hence the minor version bump to 0.10.0. See `docs/TODO_TOKENIZERS_0_6_MIGRATION.md`. 0.7.x also ships the Hugging Face Rust `tokenizers` crate as an SE-0482 `staticLibrary` artifactbundle, resolving the earlier Xcode module-map blocker that pinned the project to 0.5.x. Requires Swift 6.2 / Xcode 26.
- **SwiftAcervo upgraded 0.19.2 → 0.23.0**: pins to the latest published release for shared model resolution and caching.

### Documentation

- **`breathOffsets` / Glosa integration contract**: added `REQUIREMENTS-glosa-integration.md` pinning the `breathOffsets` contract for upstream Glosa consumers. No code change was required — the breath happy-path API shipped in v0.9.0. One of four coordinated docs across SwiftCompartido, SwiftVoxAlta, and glosa-av.

## [0.9.0] - 2026-06-16

### Added

- **Qwen3-TTS breath phrasing seams (`breathOffsets`)**: `Qwen3TTSModel.generate(...)` now accepts an optional `breathOffsets` array of unicode-scalar indices into `text`. Each index becomes a cut point that partitions the utterance into independently-synthesised, concatenated sub-utterances (silent breath seams). Passing an empty array (or calling the overload without the parameter) disables chunking and is byte-identical to the pre-`breathOffsets` API.
- **Gated `[lang]` visibility at the codec-prefill language boundary**: the `[lang]` token is now surfaced at the codec-prefill language boundary under explicit gating, improving language-switch handling during Qwen3-TTS synthesis.

- **Audio Component Registry (P1 Models)**: SNAC and Mimi audio codecs now register with SwiftAcervo Component Registry at module initialization via `ComponentDescriptor`. This enables:
  - Declarative model metadata (file lists, memory requirements, codec parameters)
  - Intelligent downloads by Acervo (knows exact files and size before model code runs)
  - Shared model caching across all intrusive-memory projects at `~/Library/SharedModels/`
  - Automatic verification of required files before inference

- **Acervo CDN Integration**: Audio models now integrate seamlessly with SwiftAcervo's unified model resolution system:
  - Automatic caching at `~/Library/SharedModels/<namespace>_<repo>/`
  - Legacy path auto-migration from `~/Library/Caches/intrusive-memory/Models/`
  - Offline availability (models persist across app restarts)
  - Shared cache accelerates repeated model loading

- **ComponentDescriptor Pattern Documentation**: Comprehensive guide in `AGENTS.md` explains:
  - Pattern structure (enums, file lists, descriptors, registration triggers)
  - Usage in model loading workflows
  - Benefits (declarative, discoverable, testable, resilient)
  - Full implementation examples

### Changed

- **README.md Audio Model Management**: New section documents:
  - Automatic downloads on first use
  - Storage location (`~/Library/SharedModels/`)
  - P1 models (SNAC, Mimi) with component IDs
  - Acervo integration benefits

### Performance Improvements

- **Offline availability**: Models cached locally after first download, eliminating network dependencies for repeated use
- **Faster startup**: ComponentDescriptor metadata available before model inference, enabling optimized loading UI
- **Shared cache efficiency**: Multiple apps reuse the same model files, reducing disk usage and bandwidth

---

## [Previous Versions]

For information on earlier features and implementations, see the git log and project issues.
