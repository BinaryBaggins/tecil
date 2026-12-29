# Tecil

Tecil currently opens a desktop window displaying “Tecil”.

## Development

Install Node.js 22.12+ (22 LTS or a newer LTS) with npm, stable Rust via
rustup, and the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/)
for Windows, Linux or macOS.

From the repository root, run `npm ci` to install the locked dependencies.
Run `npm run tauri dev` to start Vite and open the desktop window. The first
launch also downloads and compiles Rust dependencies.

For frontend development alone, run `npm run dev` and open
[the local preview](http://127.0.0.1:1420). Stop it before starting Tauri
because both commands use the same port.

## Build

- `npm run build` checks Svelte and TypeScript and builds the frontend in `dist/`.
- `npm run tauri build -- --no-bundle` builds the frontend and a release
  executable in `src-tauri/target/release/` for the host platform. The executable
  is named `tecil.exe` on Windows and `tecil` on Linux and macOS.

Copyright © 2026 BinaryBaggins. All rights reserved.
