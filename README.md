<div align="center">

# Ivory

**Android Runtime & Kernel · Reverse Engineering · Systems & AI-Native Tooling**

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&color=10B981&center=true&vCenter=true&width=640&lines=Android+Runtime+%26+Kernel+Hooking;Reverse+Engineering+%26+Protocol+Analysis;Kanxue+Academy+Security+Lecturer;Systems+Engineering+%26+AI-Native+Tooling" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://ivory.cafe"><strong>ivory.cafe</strong></a> ·
  <a href="https://ivory.cafe/projects"><strong>Projects</strong></a> ·
  <a href="https://ivory.cafe/resume"><strong>Resume (ZH)</strong></a> ·
  <a href="https://ivory.cafe/resume-en"><strong>Resume (EN)</strong></a> ·
  <a href="https://r0dump.com"><strong>r0dump.com</strong></a> ·
  <a href="mailto:contact@ivory.cafe"><strong>contact@ivory.cafe</strong></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/output/pacman-contribution-graph.svg">
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/tiwe0/tiwe0/output/pacman-contribution-graph.svg">
</picture>

</div>

---

### Overview

Mobile security, reverse engineering & Rust/C++ systems engineer focused on **Android ARM64 binary emulation (`runidbg`)**, **Android Runtime (`ART` / `DEX` / `JNI`)**, **low-level stealth hooking** (`PTE` page-table switching, `Zygisk`, `LSPlant`, `Xposed`), **protocol / `JSVMP` / `OLLVM` deobfuscation**, and **AI-augmented reversing toolchains** (`MCP`).

- **Security Instruction** — Security & Reverse Engineering Lecturer at **Kanxue Academy (Pediy)** *(2026–Present)*
- **Industry Practice** — Mobile Security & Reverse Engineering Engineer *(2025–Present)*: commercial mobile/web risk-control SDK assessment, custom ARM64 VMP & Web `JSVMP` deobfuscation (`x-gnarly`), `Unicorn` emulation, and distributed `Xposed` RPC instrumentation harnesses
- **Independent Research** — Independent Systems & Binary Security Researcher *(2023–2025)*: OS internals (Linux 0.12 kernel annotation & `x86` browser emulator), compiler/AST design, ELF-vs-PE binary diffing & `Detours` hook PoC (`URW`), and Godot 3 → 4 bytecode migration (`Door in the Woods`)
- **Academic Background** — B.S. in **Mathematical Statistics** *(Pilot Program)*, School of Economics, **Xiamen University** *(2018–2023)*

---

### Selected Projects & Research

#### Android Runtime, Kernel & Security

- **[runidbg](https://github.com/tiwe0/runidbg)** · [VMP & 4-Gods Write-Up (EN)](https://ivory.cafe/posts/arm64-vmp-trace-analysis-tiktok-4gods-en) · [Anti-Fraud SDK Write-Up (EN)](https://ivory.cafe/posts/dissecting-android-antifraud-sdk-runidbg-trace-en)  
  Pure-Rust Android ARM64 `.so` emulator, `runidbg-zygisk` on-device Unicorn/QBDI dual-backend hybrid tracer, distributed VMP lifter (`vm --merge-by-bcmem`), cross-trace verified decompiler (`decompile --verify-trace`), multi-trace protocol differ (`batch-diff`), and time-travel debugger — up to `480×` KVM/HVF speedup, `17.03M insns/s` `.rtrace`, 41-tool MCP server, and open-source TikTok Four-Gods simulation.

- **[r0dump](https://github.com/tiwe0/r0dump)** · [r0dump.com](https://r0dump.com) · [Technical Note](https://ivory.cafe/posts/r0dump-fart-to-android-16)  
  Active-invocation ART method recovery & DEX unpacking system ported to **Android 16 / LineageOS 23.2** — covering classloader chain capture, in-memory DEX reconstruction, automated diagnostics, and `R0dump Manager`.

- **[Dejavu](https://github.com/tiwe0/Dejavu)**  
  Android `arm64` runtime C compilation & hooking engine embedding **Lua + TinyCC** to compile freestanding C in memory, featuring `dejavuctl` REPL, `hookx` scripting API, optional `Zygisk` / `LSPlant` integration, and 16 KB page-size support across Android 8–15 (API 26–35).

- **[wxshadow-hook-poc](https://github.com/tiwe0/wxshadow-hook-poc)** · [Technical Note](https://ivory.cafe/posts/android-kernel-wxshadow-hook-lab)  
  Android kernel page-level stealth hook lab on Pixel 7 — decomposing `PTE` transactions, shadow/original page views, `IABT`/`DABT` exception routing, page-identity checks, and clean teardown into verifiable states.

- **Protocol & Web Deobfuscation**  
  Pure-Python algorithm reconstruction of Web `x-gnarly` via AST transformations & `JSVMP` trace instrumentation; `Unicorn`-based native parameter emulation; Cronet & Protobuf traffic-inspection modules; distributed `Xposed` RPC testing & telemetry harnesses across physical Android device clusters.

#### Systems, AI Tooling & Graphics

- **[GeoChat](https://github.com/tiwe0/GeoChat)** · [Technical Note](https://ivory.cafe/posts/llm-meets-geogebra)  
  Local-first AI math visualization app (`Tauri` · `React` · `Bun`) driving GeoGebra reliably through explicit syntax boundaries, AST validation, asynchronous command feedback, and native tool calling.

- **LBuild / Lambda64**  
  Secondary development of an `ARM64` operating system & cold-image build system in **Common Lisp** targeting `QEMU virt`, spanning supervisor boot, VirtIO graphics, input, storage, and networking.

- **[Stardew Valley HD-2D](https://github.com/tiwe0/sdv-hd2d-release)** · **Door in the Woods (Godot 3 → 4)** · **[URW Localization PoC](https://ivory.cafe/posts/localization-as-a-systems-project)**  
  Octopath-style 3D stage lighting, shadows, bloom, depth of field & 3D weather SMAPI rendering mod; Godot decompilation, bugfixing, mod loader & engine upgrade to v4; Linux-vs-Windows symbol diffing + `Detours` / DLL injection Chinese rendering PoC.

- **Systems Reading & Open Knowledge**  
  Line-by-line annotated **Linux 0.12** source reader with in-browser `x86` emulator & memory visualizer; Chinese translations of core *Emacs Lisp* documentation, *Frida JavaScript API*, and symmetric shadowcasting algorithms.

---

### Metrics & Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github_dark/3-stats.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github/3-stats.svg">
    <img height="175" alt="GitHub Stats" src="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github/3-stats.svg">
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github_dark/1-repos-per-language.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github/1-repos-per-language.svg">
    <img height="175" alt="Top Languages" src="https://raw.githubusercontent.com/tiwe0/tiwe0/cards/github/1-repos-per-language.svg">
  </picture>
</p>

Last 7 days (WakaTime):
<!--START_SECTION:waka-->

```txt
No activity tracked
```

<!--END_SECTION:waka-->

---

### Core Stack

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" height="36" alt="C" title="C" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="36" alt="C++" title="C++" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" height="36" alt="Rust" title="Rust" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="36" alt="Python" title="Python" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="36" alt="TypeScript" title="TypeScript" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="36" alt="JavaScript" title="JavaScript" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/lua/lua-original.svg" height="36" alt="Lua" title="Lua" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" height="36" alt="Android" title="Android" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="36" alt="Linux" title="Linux" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tauri/tauri-original.svg" height="36" alt="Tauri" title="Tauri" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="36" alt="React" title="React" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" height="36" alt="Vue" title="Vue" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="36" alt="FastAPI" title="FastAPI" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="36" alt="Docker" title="Docker" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/godot/godot-original.svg" height="36" alt="Godot" title="Godot" />
  <img width="10" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vim/vim-original.svg" height="36" alt="Vim" title="Vim" />
</p>

---

<div align="center">

**Contact** — [contact@ivory.cafe](mailto:contact@ivory.cafe) · WeChat: `I0v0ry` *(please include context)* · Blog & Notes: [ivory.cafe](https://ivory.cafe)  
*Open to remote engineering roles, security research, technical instruction, and focused consulting.*

<br>

<img src="https://visitor-badge.laobi.icu/badge?page_id=tiwe0.tiwe0" alt=" visitors" />

</div>
