<div align="center">
  <img src="https://forgebd.lip-bd.workers.dev/lipix-icon.png" alt="Lipix Logo" width="110" />

  <h1>Lipix 🇧🇩</h1>

  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Ultra-Fast+Phonetic+Bengali+Input+Engine;Written+in+Rust+for+Linux+%26+Windows;Zero+Bloat+%E2%80%A2+Offline-First+%E2%80%A2+Material+You+UI" alt="Lipix Banner" />

  <p>
    <a href="https://forgebd.lip-bd.workers.dev/">
      <img src="https://img.shields.io/badge/🌐_Website-ForgeBD-0EA5E9?style=for-the-badge&labelColor=0F1420" alt="ForgeBD Website" />
    </a>
    <a href="https://github.com/Adyan06BD/Lipix/stargazers">
      <img src="https://img.shields.io/github/stars/Adyan06BD/Lipix?style=for-the-badge&color=FACC15&labelColor=0F1420" alt="GitHub Stars" />
    </a>
    <a href="https://github.com/Adyan06BD/Lipix/issues">
      <img src="https://img.shields.io/github/issues/Adyan06BD/Lipix?style=for-the-badge&color=F43F5E&labelColor=0F1420" alt="GitHub Issues" />
    </a>
    <img src="https://img.shields.io/badge/License-GPLv3-22C55E?style=for-the-badge&labelColor=0F1420" alt="License GPLv3" />
  </p>
</div>

---

### ⚡ Why Lipix?
**Lipix** is a next-generation, open-source phonetic Bengali (Bangla) input method engine engineered in **Rust** to deliver instant candidate lookup and rock-solid stability across modern **Linux** (Wayland & X11) and **Windows** desktops.

* 🚀 **Sub-Millisecond Transliteration:** Native Rust core engine with zero garbage-collection pauses.
* ⌨️ **Intuitive Avro-Style Phonetics:** Type Bangla naturally using familiar phonetic rules and smart candidate ranking.
* 🖥️ **True Cross-Platform Design:** Clean system tray toggle, customizable hotkeys, and a sleek Material You candidate popup.
* 🛡️ **100% Offline & Private:** Zero cloud dependency or keystroke telemetry.

---

### 🧩 Workspace Architecture
```text
Lipix/
├── crates/
│   ├── lipix-core/          # Phonetic parser, transliteration rules & dictionary engine
│   ├── lipix-ime-linux/     # Linux Wayland / X11 input method integration
│   ├── lipix-ime-windows/   # Windows TSF / system input backend
│   ├── lipix-ui/            # Material You candidate popup & settings interface
│   └── lipix-app/           # Main desktop binary & system tray controller
└── dictionary/              # High-speed Bengali phonetic lexicon
