<div align="center">
  <img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/preceptor-logo-512.png?v=m04b" alt="Preceptor OS Official 3D Emblem (M04-B)" width="136" height="136" />
  <h1>Preceptor OS</h1>
  <p><strong>Ordo Preceptoris · Sovereign AI Engineering &amp; Workstation Linux Distribution</strong></p>

  <p>
    <a href="https://preceptor.eriktonon.com">
      <img src="https://img.shields.io/badge/Official_Portal-preceptor.eriktonon.com-C81D2A?style=for-the-badge&logo=linux&logoColor=white" alt="Official Portal preceptor.eriktonon.com" />
    </a>
    <a href="https://github.com/preceptor-os/preceptor-cve-center/releases">
      <img src="https://img.shields.io/github/v/release/preceptor-os/preceptor-cve-center?label=CVE%20Center&color=1F6FEB&style=for-the-badge&logo=rust&logoColor=white" alt="Preceptor CVE Center Release" />
    </a>
    <a href="https://github.com/preceptor-os/deepevil/releases">
      <img src="https://img.shields.io/github/v/release/preceptor-os/deepevil?label=DeepEvil&color=C99E56&style=for-the-badge&logo=tauri&logoColor=black" alt="DeepEvil Latest Release" />
    </a>
    <a href="https://github.com/preceptor-os/turcopoles">
      <img src="https://img.shields.io/badge/Turcopoles-MIT_Sovereign_Fork-282C35?style=for-the-badge&logo=electron&logoColor=white" alt="Turcopoles Repository" />
    </a>
    <a href="https://github.com/sponsors/eriktonon">
      <img src="https://img.shields.io/badge/Sponsor-GitHub_Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Base-Arch_%2F_CachyOS_x86--64--v3-1793D1?style=flat-square&logo=archlinux&logoColor=white" alt="Arch / CachyOS x86-64-v3" />
    <img src="https://img.shields.io/badge/Desktop-KDE_Plasma_6_Wayland-1D99F3?style=flat-square&logo=kde&logoColor=white" alt="KDE Plasma 6 Wayland" />
    <img src="https://img.shields.io/badge/Storage-Btrfs_%2B_Snapper_%2B_nodatacow-2E7D32?style=flat-square" alt="Btrfs + Snapper + nodatacow" />
    <img src="https://img.shields.io/badge/Hardening-Full_RELRO_%2B_BIND__NOW_%2B_NX-C81D2A?style=flat-square" alt="ELF Hardening" />
    <img src="https://img.shields.io/badge/Installer-100%25_Offline_Calamares-37474F?style=flat-square" alt="100% Offline Calamares" />
  </p>
</div>

---

> **Official Reference & Update Hub**
> This GitHub organization hosts the open-source native tools, desktop applications, and verified release endpoints shipped with **Preceptor OS**.
> Signed Gold ISOs (`v1.6.1 "Ordo"`), hardware compatibility notes, and SHA-256 verification manifests are published at [preceptor.eriktonon.com](https://preceptor.eriktonon.com).

---

## Official Repositories & Update Endpoints

| Repository | Role in Preceptor OS | Stack & License | Update / Release Channel |
| :--- | :--- | :--- | :--- |
| [**`preceptor-cve-center`**](https://github.com/preceptor-os/preceptor-cve-center) | Native Security, CVE, CISA KEV, Electron EOL, RAM Drift & Boot-Health audit engine with zero-injection Polkit upgrade helpers | Rust (`Full RELRO`) + Qt6 · **MIT** | [`Releases`](https://github.com/preceptor-os/preceptor-cve-center/releases) · `preceptor-cve-center self-check` |
| [**`deepevil`**](https://github.com/preceptor-os/deepevil) | Sovereign desktop AI research engine with 7-pole worldwide federation, embedded `llama-server`, Lightpanda SPA reader, and zero-ABI `node:sqlite` + FTS5 | Rust / Tauri v2 + Node 22 · **Apache-2.0** | [`Releases`](https://github.com/preceptor-os/deepevil/releases) (`AppImage`, `.deb`, `PKGBUILD`, `.msi`, `.dmg`) |
| [**`turcopoles`**](https://github.com/preceptor-os/turcopoles) | Local-first AI meeting recorder and transcription desktop app with zero bots and Beaucéant branding (independent MIT fork of [`FrigadeHQ/yogurt`](https://github.com/FrigadeHQ/yogurt) by [Frigade](https://frigade.com)) | Electron + Rust Native Helpers · **MIT** | [`Releases`](https://github.com/preceptor-os/turcopoles/releases) (`latest-linux.yml`, `latest-mac.yml`, `latest.yml`) |

---

## Visual Tour

| Boot Splash (`Plymouth L1`) | KDE Plasma 6 Wayland Desktop | 100% Offline Calamares Developer Kit |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/02-boot-plymouth-l1.png" alt="Preceptor OS Plymouth Boot L1" width="280" /> | <img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/03-live-desktop-breeze.png" alt="Preceptor OS KDE Plasma 6 Wayland Desktop" width="280" /> | <img src="https://raw.githubusercontent.com/preceptor-os/.github/main/assets/05-setup-developer-kit.png" alt="Preceptor OS Offline Calamares Developer Kit" width="280" /> |

---

## Cryptographic Verification (`Preceptor OS v1.6.1 "Ordo"`)

Always verify the official ISO checksum before flashing media:

```bash
# Official sanitized public edition (v1.6.1 "Ordo", 5.93 GiB)
echo "fa87105e70b2f7dd968c7f228af0c675e462c0629b097f26f24abd39655edddf  preceptor-os-1.6.1-x86_64.iso" \
  | sha256sum -c -
```

Download links and release notes: [https://preceptor.eriktonon.com](https://preceptor.eriktonon.com)

---

## Sponsor & Voluntary Support

Preceptor OS and its open-source tooling are distributed free of charge with zero telemetry. Voluntary sponsorships help fund build runners, bare-metal hardware testing, and mirror bandwidth:

- **GitHub Sponsors (Official):** [https://github.com/sponsors/eriktonon](https://github.com/sponsors/eriktonon)

| Network | Address |
| :--- | :--- |
| **Solana (`SOL`)** | `3E8L1Hdqe7Xk6GCrzHbtY5sReAfLFc9CdwgZxP7qaoHq` |
| **Bitcoin (`BTC` Native SegWit)** | `bc1q0hr95ay33rtazfepg64yddf52q3yqh7ud83cza` |
| **Ethereum (`ETH` Mainnet / L2)** | `0xE69FCE4Fa35CF3bd98F496337b1eA223270b2c92` |
