# TU Dresden LaTeX Template Collection

This repository provides pre-configured LaTeX templates for academic works at TU Dresden. It supports both the **new Corporate Design (CD 2023+)** based on [`tudcd-scr`](https://github.com/tud-cd/tudcd-scr) and the **classic Corporate Design** (`tudscr`).

Both templates are optimized to be compiled using **LuaLaTeX**.

This repository is meant as a starting point for people who prefer working with LaTeX locally, building their documents with a **Makefile** and tracking their writing with **version control (Git)**, rather than using an online editor like Overleaf. Use it as a template for your own repository and start writing.

---

## 1. Prerequisites & Installation

To build the class files and compile the documents, you need a TeX distribution and build tools installed on your system.

### A. TeX Distribution (TeX Live 2023 or newer)

A full TeX installation is recommended to ensure all Noto fonts, `expl3`, and `l3build` packages are available.

* **Fedora:**
  ```bash
  sudo dnf check-update
  sudo dnf install texlive-scheme-full make

* **Ubuntu:**
  ```bash
  sudo apt update
  sudo apt install texlive-full build-essential
  ```

---

## License

The original files of this project are released under the [MIT License](LICENSE).
Bundled third-party components keep their own licenses: the `tudcd-scr` class files
(`vendor/tudcd-scr/`, `cls/tudcd/`) are under the LPPL 1.3c, and the TU Dresden logos
are subject to the TU Dresden corporate design guidelines. See [LICENSE](LICENSE) for details.
