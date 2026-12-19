# worker-artifacts

Runtime archives for the Contract Master DeepSeek worker VM (`d3hl/pve-orchenv`,
`worker_host` role). The role downloads them over HTTPS during configure and checks each
against the SHA-256 recorded by the operator. This repository holds no source code of its
own; the archives are unmodified upstream binaries, repackaged into the layout the role
unpacks, with their licenses.

Files are in the [releases](https://github.com/d3hl/worker-artifacts/releases).

## Release `worker-runtimes-2026-12-19`

| Archive | SHA-256 | Contents | Source | License |
|---|---|---|---|---|
| `orca-1.4.314-linux-x64.tar.gz` | `167e03c9b880d4c4a2da17d74371254e1768232e7600741d9b03229a586aa4e0` | One top folder `orca-1.4.314-linux-x64/` with the extracted contents of the official `orca-linux.AppImage` plus `LICENSE.orca` | [stablyai/orca](https://github.com/stablyai/orca) [v1.4.314](https://github.com/stablyai/orca/releases/tag/v1.4.314) `orca-linux.AppImage` (sha256 `9c627cf7421918520133b13b37b7859071810e880efe8d6d2bcf3ec18ce6bfaf`, as published by GitHub) | MIT ([LICENSE](https://github.com/stablyai/orca/blob/v1.4.314/LICENSE)); Electron and Chromium notices are inside the archive (`LICENSE.electron.txt`, `LICENSES.chromium.html`) |

OpenCode is unchanged; its archive stays in `worker-runtimes-2026-12-04`.

## Release `worker-runtimes-2026-12-18`

| Archive | SHA-256 | Contents | Source | License |
|---|---|---|---|---|
| `orca-1.4.311-linux-x64.tar.gz` | `32ba6662efe89fe9540f501e6f2f82aafe874d475ef8b4c5a7c839dfd71b8602` | One top folder `orca-1.4.311-linux-x64/` with the extracted contents of the official `orca-linux.AppImage` plus `LICENSE.orca` | [stablyai/orca](https://github.com/stablyai/orca) [v1.4.311](https://github.com/stablyai/orca/releases/tag/v1.4.311) `orca-linux.AppImage` (sha256 `2d9807218dd7d0b3815bf72c8fdfe0a4820ddf0c73320f0b972e406e1f2089dc`, as published by GitHub) | MIT ([LICENSE](https://github.com/stablyai/orca/blob/v1.4.311/LICENSE)); Electron and Chromium notices are inside the archive (`LICENSE.electron.txt`, `LICENSES.chromium.html`) |

OpenCode is unchanged; its archive stays in `worker-runtimes-2026-12-04`.

## Release `worker-runtimes-2026-12-04`

| Archive | SHA-256 | Contents | Source | License |
|---|---|---|---|---|
| `opencode-2.1.4-linux-x64.tar.gz` | `d1bbf4cfb444bb152058e370980bea03918012f69663a13646d1ffb379b821c6` | `opencode` (v2.1.4, sha256 `ca9b3ee262e33bb4e7aa0e1230dc61086a474c8c8016b980081d0719712fd2e7`) and `LICENSE` at the archive root | [anomalyco/opencode](https://github.com/anomalyco/opencode) v2.1.4; no published 2.1.4 release asset exists, so the binary is the one already verified on the existing worker host. It runs on x86-64-v2 CPUs without AVX2. | MIT ([LICENSE](https://github.com/anomalyco/opencode/blob/v2.1.4/LICENSE)) |
| `orca-1.4.281-linux-x64.tar.gz` | `0d3c1fd3aa064e4de7a2073228ab42884c70620a2f971e76807133f742835dc0` | One top folder `orca-1.4.281-linux-x64/` with the extracted contents of the official `orca-linux.AppImage` plus `LICENSE.orca` | [stablyai/orca](https://github.com/stablyai/orca) [v1.4.281](https://github.com/stablyai/orca/releases/tag/v1.4.281) `orca-linux.AppImage` (sha256 `4cf748cb5b360a1f532845ad88fcf54a99045274ae994fc4d914b73a98b9d893`, as published by GitHub) | MIT ([LICENSE](https://github.com/stablyai/orca/blob/v1.4.281/LICENSE)); Electron and Chromium notices are inside the archive (`LICENSE.electron.txt`, `LICENSES.chromium.html`) |

All archives are built reproducibly (`tar --sort=name --owner=0 --group=0
--numeric-owner`, fixed mtime) with group and other write removed.
