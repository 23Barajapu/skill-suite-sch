# Skill Suite Sch: Universal AI Agent & Skill Suite Installer

Installer dan pengelola **179 Skill Unik** serta **3 Plugin Antigravity** (`RTK`, `Superpowers`, dan `agy-fast`) untuk **Google Antigravity, Kiro IDE, Claude Code, Windsurf, Cursor, dan VS Code / Cline** di Windows, macOS, dan Linux.

[![OS: Windows](https://img.shields.io/badge/OS-Windows-0078D6?logo=windows&logoColor=white)](#1-windows-powershell)
[![OS: macOS](https://img.shields.io/badge/OS-macOS-000000?logo=apple&logoColor=white)](#2-macos-dan-linux-bash)
[![OS: Linux](https://img.shields.io/badge/OS-Linux-FCC624?logo=linux&logoColor=black)](#2-macos-dan-linux-bash)
[![Skills: 179](https://img.shields.io/badge/Skills-179%20Unique-brightgreen)](#paket-skill-yang-tersedia-13-paket)
[![Packages: 13 Modules](https://img.shields.io/badge/Packages-13%20Modules-blueviolet)](#paket-skill-yang-tersedia-13-paket)
[![Plugins: 3](https://img.shields.io/badge/Plugins-RTK%2C%20Superpowers%20%26%20agy--fast-blue)](#plugin-ekosistem)

---

## Instalasi Cepat

### 1. Windows (PowerShell)

Jalankan langsung tanpa clone repositori:

```powershell
irm https://raw.githubusercontent.com/23Barajapu/skill-suite-sch/main/scripts/skill.ps1 | iex
```

`scripts/skill.ps1` mendeteksi AI Agent yang terpasang, menampilkan pemilih target dan 13 paket skill (tekan **Enter** untuk semua default), serta mengunduh repositori skill secara otomatis ke folder sementara bila belum tersedia di lokal.

### 2. macOS dan Linux (Bash)

```bash
curl -fsSL https://raw.githubusercontent.com/23Barajapu/skill-suite-sch/main/scripts/skill.sh | bash
```

> **Catatan status `skill.sh`**: Skrip `scripts/skill.sh` saat ini membaca folder repositori skill dari direktori kerja lokal dan belum memanggil auto-download maupun filter `--package` di `run_install()`. Jika folder skill lokal belum ada, gunakan Windows (`scripts/skill.ps1`) atau clone masing-masing sub-repositori terlebih dahulu sebelum menjalankan `./scripts/skill.sh`.

---

## Daftar Isi

1. [Fitur Utama](#fitur-utama)
2. [Target AI Agent dan Direktori Konfigurasi](#target-ai-agent-dan-direktori-konfigurasi)
3. [Paket Skill yang Tersedia (13 Paket)](#paket-skill-yang-tersedia-13-paket)
4. [Opsi dan Parameter CLI](#opsi-dan-parameter-cli)
5. [Plugin Ekosistem](#plugin-ekosistem)
6. [Dokumentasi Lengkap](#dokumentasi-lengkap)
7. [Lisensi dan Kontributor](#lisensi-dan-kontributor)

---

## Fitur Utama

- **Dukungan Multi-Agent**: Menulis konfigurasi ke 6 lingkungan kerja sekaligus (Google Antigravity, Kiro IDE, Claude Code, Windsurf, Cursor, dan VS Code / Cline).
- **Deteksi Lingkungan Otomatis**: Memindai direktori konfigurasi dan binary CLI tiap AI Agent yang terpasang di perangkat.
- **Pemilihan Target & Paket Interaktif**: Mendukung pemilihan agen target dan paket skill tertentu atau seluruh paket default dengan menekan **Enter**.
- **Pemuatan On-Demand**: Struktur `SKILL.md` memuat instruksi lengkap hanya saat skill relevan dipanggil.
- **Tanpa Dependensi Tambahan**: Berjalan langsung di PowerShell bawaan Windows atau Bash di macOS/Linux (membutuhkan `git` untuk pengunduhan repositori).

---

## Target AI Agent dan Direktori Konfigurasi

Installer menyelaraskan format berkas aturan sesuai standar masing-masing target:

| AI Agent / IDE | Jalur Pemasangan Konfigurasi | Format Aturan |
| :--- | :--- | :--- |
| **Google Antigravity** | `~/.gemini/config/skills/`<br>`~/.gemini/config/plugins/` | Native `SKILL.md` & Plugins |
| **Kiro IDE** | `~/.kiro/skills/` | Native `SKILL.md` |
| **Claude Code / Desktop** | `~/.claude/skills/`<br>`~/.claude/rules/` | Native `SKILL.md` & Rules `.md` |
| **Windsurf (Codeium)** | `~/.codeium/windsurf/rules/` | Global Rules `.md` |
| **Cursor IDE** | `~/.cursor/rules/` | Cursor Rules `.mdc` |
| **VS Code / Cline** | `~/.cline/rules/` | Markdown Rules `.md` |

---

## Paket Skill yang Tersedia (13 Paket)

Seluruh **179 Skill Unik** berasal dari 13 repositori upstream yang dipetakan ke 13 paket berikut:

| No | Nama Paket | Jumlah Terpetakan | Cakupan Fungsional |
| :---: | :--- | :---: | :--- |
| **1** | **Anti-Slop** | 7 | Desain UI terarah, copywriting non-AI, aksesibilitas WCAG, layout responsif, reproduksi piksel, dan komentar kode. |
| **2** | **Caveman & Token Efficiency** | 26 | Respons ringkas hemat token, kompresi memori, knowledge graph kode (`graphify`), dan kontrol kualitas. |
| **3** | **Ponytail** | 7 | Implementasi minimalis, audit bloatware, pelacakan shortcut teknis, dan review diff. |
| **4** | **Agent Core Engineering** | 26 | Desain API, TDD, audit keamanan, debugging sistematis, migrasi, dan CI/CD pipeline. |
| **5** | **Engineering & Productivity** | 41 | Praktik rekayasa TDD, safe refactor, triage issue/PR, migrasi tipe, dan manajemen setup agen. |
| **6** | **RTK Specialist** | 13 | CLI token proxy, TDD Rust, optimasi performa CLI, dan review keamanan hook. |
| **7** | **REA - Reverse Engineering Anything** | 7 | Analisis biner native, aplikasi Electron/JS, runtime browser, perbaikan bug boundary, dan AgentEnv. |
| **8** | **Apple Design & Motion** | 21 | Desain interaksi Apple, animasi web dan Expo, audit motion, perbaikan CLS, UI polish, dan Swift modern. |
| **9** | **Security Audit & Pen-Testing** | 1 | Panduan audit keamanan dan pen-testing untuk codebase, API, service, dan CLI. |
| **10** | **Superpowers Workflow** | 15 | Brainstorming, penulisan rencana, TDD, git worktree, dan orkestrasi sub-agen paralel. |
| **11** | **Chrome DevTools MCP** | 8 | Otomasi dan inspeksi browser via Chrome DevTools MCP, audit a11y, LCP, dan memory leak. |
| **12** | **ARTEMIS Mobile Testing** | 1 | Pengujian otomatis Android, eksplorasi UI lintas aplikasi, Logcat, dan kontrol ADB. |
| **13** | **UI/UX Pro Max** | 7 | Design intelligence (80 styles, 194 palet, 74 font pairing, 141 pedoman UX), brand, design system, slides, banner, dan UI styling. |

> **Catatan jumlah**: Pemetaan global terverifikasi berjumlah **179 skill unik** (beberapa modul upstream berbagi nama skill atau alias direktori).

---

## Opsi dan Parameter CLI

### Windows (`scripts/skill.ps1`)

| Parameter | Fungsi / Kegunaan |
| :--- | :--- |
| *(tanpa argumen)* | Mode interaktif: deteksi AI Agent otomatis dan pemilihan paket (Enter untuk default). |
| `-Target <all\|1,2\|nama>` | Menentukan target pemasangan (`antigravity`, `kiro`, `claude`, `windsurf`, `cursor`, `vscode`, `all`, atau nomor `1`-`6`). |
| `-Package <all\|1,13>` | Menentukan paket skill yang dipasang (contoh: `1,6,10` atau `all`). |
| `-NonInteractive` / `-Yes` / `-Y` | Menjalankan instalasi tanpa prompt konfirmasi interaktif. |
| `-Force` | Menimpa berkas skill dan plugin yang sudah ada dengan versi terbaru. |
| `-CloneLocal` | Mengkloning repositori skill terpilih ke direktori workspace lokal sebelum pemasangan. |
| `-Check` | Mengaudit pemetaan skill global terhadap `$SKILL_MAP`. |
| `-TargetDir <path>` | Mengubah direktori target skills Antigravity bawaan. |

### macOS dan Linux (`scripts/skill.sh`)

| Parameter | Fungsi / Kegunaan |
| :--- | :--- |
| *(tanpa argumen)* | Mode interaktif untuk memilih target agen. |
| `--target <all\|1,2\|nama>` / `-t` | Menentukan target pemasangan (`antigravity`, `kiro`, `claude`, `windsurf`, `cursor`, `vscode`, `all`, atau nomor `1`-`6`). |
| `--yes` / `-y` / `--non-interactive` | Menjalankan instalasi tanpa prompt konfirmasi. |
| `--force` / `-f` | Menimpa berkas skill yang sudah ada. |
| `--check` | Menghitung jumlah skill yang terpasang di `~/.gemini/config/skills`. |
| `--package` / `-p`, `--clone` | Terparsing oleh skrip, belum diaktifkan pada logika `run_install()`. |

---

## Plugin Ekosistem

Dipasang ke `~/.gemini/config/plugins/` saat target **Google Antigravity** dipilih:

1. **RTK Plugin (`~/.gemini/config/plugins/rtk`)**:  
   Mengonfigurasi lifecycle hook `PreToolUse` (`rtk hook antigravity`) dan aturan `rules/AGENTS.md` untuk memadatkan keluaran perintah terminal yang berulang.
2. **Superpowers Plugin (`~/.gemini/config/plugins/superpowers`)**:  
   Menyediakan definisi plugin workflow agen untuk perencanaan spesifikasi, delegasi sub-agen, dan verifikasi sebelum selesai.
3. **agy-fast Plugin (`~/.gemini/config/plugins/agy-fast`)**:  
   Plugin akselerator MCP (membutuhkan Node.js >= 20) untuk batched search, symbol-aware slice reading, atomic multi-hunk edit, concurrent checks, dan session snapshot.

---

## Dokumentasi Lengkap

- [Katalog Lengkap Skill & Plugin](CATALOG_SKILLS_DAN_PLUGIN.md)
- Panduan Antigravity: `~/.gemini/antigravity/builtin/skills/antigravity_guide/SKILL.md`

---

## Lisensi dan Kontributor

Seluruh skill dan plugin berasal dari proyek komunitas masing-masing upstream (`addyosmani`, `miqdadbadjuber`, `emilkowalski`, `JuliusBrussee`, `DietrichGebert`, `mattpocock`, `rtk-ai`, `morluto`, `obra`, `ChromeDevTools`, `google`, `cloudflare`, `INK-Q`) dan mengikuti lisensi MIT / Apache 2.0 dari tiap repositori asli.
