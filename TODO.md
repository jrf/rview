# TODO

## Now

## Next

- [ ] Sixel protocol support #feature
- [ ] Stdin piping support (`curl ... | imgterm -`) #feature
- [ ] Animated GIF playback #feature

## Later

- [ ] Similar image search via embeddings (ort + ONNX Runtime, cosine similarity) #feature
- [ ] Mouse-based pan/zoom in interactive mode #feature

## Done

- [x] Directory picker (o) with fuzzy filter, switches gallery to chosen dir #feature
- [x] Multi-select with confirmation prompts (Space, a/A, d/D) #feature
- [x] Recoverable Trash deletion by default with explicit permanent deletion (d/D) #improvement
- [x] Terminal lifecycle guard for cleanup on error and panic paths #bug
- [x] Deterministic incremental directory scan batches with surfaced errors #improvement
- [x] Bounded, platform-aware thumbnail disk cache with atomic writes #improvement
- [x] Graphics backend boundary for future protocol support #refactor
- [x] Unit tests, formatting and Clippy gates, and GitHub Actions CI #chore
- [x] Large directory scaling (streaming background scanner, incremental display) #improvement
- [x] Kitty graphics protocol encoding #feature
- [x] CLI arg parsing with clap #feature
- [x] Auto-resize to terminal dimensions #feature
- [x] Multi-file support #feature
- [x] TUI with ratatui (status bar, keyboard navigation, centered images) #feature
- [x] Thumbnail gallery grid with cursor navigation #feature
- [x] Fuzzy filename search with nucleo-matcher #feature
- [x] Semantic theming system (tokyonight, dark, light, catppuccin, nord) #feature
- [x] Grimoire-inspired UI: bordered titled blocks, search bar, help popup #improvement
- [x] LRU thumbnail cache (bounded 200 entries) #improvement
- [x] Fullscreen neighbor prefetch (background decode of N-1/N+1) #improvement
- [x] Parallel thumbnail loading with rayon #improvement
- [x] turbojpeg fast path for JPEG decoding #improvement
- [x] Optimized dev profile for dependencies #chore
- [x] MP4 video playback via Kitty protocol (ffmpeg-next, 10fps, aspect-ratio-aware) #feature
