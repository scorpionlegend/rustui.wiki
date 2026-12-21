# RustUI

RustUI is a pure-Rust UI framework for modern desktop applications. It provides one shared engine for windows, rendering, layout, widgets, events, focus, text input, IME, clipboard, drag and drop, accessibility and theming, while keeping custom widgets and custom rendering first-class.

RustUI is designed to host advanced components without absorbing them. In particular, [OpenWrite](https://github.com/scorpionlegend/openwrite) remains an independent rich-text engine and plugs in through RustUI's `TextInputClient` and `Painter` contracts.

## Links

- [Roadmap](Roadmap)
- [Repository](https://github.com/scorpionlegend/rustui)
- [Architecture](https://github.com/scorpionlegend/rustui/blob/main/ARCHITECTURE.md)
- [OpenWrite integration design](https://github.com/scorpionlegend/rustui/blob/main/docs/openwrite-integration.md)
- [.rui format design](https://github.com/scorpionlegend/rustui/blob/main/docs/rui-format.md)

## Current status

The repository contains the architectural foundation: a dependency-free core, rendering contracts, a retained widget tree, platform contracts, foundational widgets, and a headless example. Native backends, production text shaping, real renderers and the optional declarative frontend are planned.

See the [Roadmap](Roadmap) for milestones and exit criteria.
