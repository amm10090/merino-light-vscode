<div align="center">

<img src="icon.png" width="84" alt="Merino Light" />

# Merino Light

**A crisp, eye-friendly cool-slate light theme for Visual Studio Code.**

*清澈克制的冷灰浅色主题 —— 五阶明度分层、语义高亮与完整浅色终端色板。*

[![VS Marketplace](https://flat.badgen.net/vs-marketplace/v/HUAYANGTIAN.merino-light?label=VS%20Marketplace&color=0969da&labelColor=1f2328)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light)
[![Installs](https://flat.badgen.net/vs-marketplace/i/HUAYANGTIAN.merino-light?label=Installs&color=1a7f37&labelColor=1f2328)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light)
[![Rate](https://flat.badgen.net/badge/Rate/%E2%98%85%E2%98%85%E2%98%85%E2%98%85%E2%98%85/c47a00?labelColor=1f2328)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light&ssr=false#review-details)
[![License](https://flat.badgen.net/badge/License/MIT/696d71?labelColor=1f2328)](LICENSE)

<br />

<img src="assets/preview.png" alt="Merino Light preview in Visual Studio Code" width="100%" />

</div>

---

## Highlights · 特性

- **5-step cool-slate surface ladder** — Recessed `#eceef2` sidebars step cleanly up through `#f6f7f9` chrome and `#fafbfc` overlays to pure `#ffffff` code and terminal surfaces.
- **Full semantic & multi-language syntax** — WCAG-conscious contrast for TypeScript, JavaScript, Python, Rust, Go, JSON, HTML/JSX, CSS, and Markdown, plus 6-color bracket pairs.
- **Complete modern VS Code UI** — Styled end-to-end across Git Diff/Merge, Command Palette, Breadcrumbs, Sticky Scroll, Inlay Hints, Jupyter Notebooks, and AI Chat sidebars.
- **Calibrated 16-color ANSI terminal** — Crisp, readable light-mode ANSI colors tuned directly against `#ffffff`.
- **Zero runtime overhead** — Pure color theme with no background scripts or extension dependencies.

---

## Dark & Light Pair · 明暗双色自动切换

Looking for a matching dark theme? Pair **Merino Light** with [**Merino Dark**](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex) ([GitHub](https://github.com/amm10090/merino-dark-vscode)) so VS Code follows your OS appearance automatically:

<img src="assets/compare.png" alt="Merino Dark and Merino Light split comparison" width="100%" />

```sh
code --install-extension HUAYANGTIAN.merino-light
code --install-extension HUAYANGTIAN.merino-dark-rex
```

```jsonc
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Merino Light",
  "workbench.preferredDarkColorTheme": "Merino Dark"
}
```

---

## Installation · 安装

### Visual Studio Marketplace

Search **Merino Light** in the Extensions view (`⇧⌘X` / `Ctrl+Shift+X`), or open [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light).

### Quick Open / CLI

Press `⌘P` (`Ctrl+P` on Windows/Linux) and run:

```text
ext install HUAYANGTIAN.merino-light
```

Or via terminal:

```sh
code --install-extension HUAYANGTIAN.merino-light
```

### Activate · 启用主题

Press `⌘K ⌘T` (`Ctrl+K Ctrl+T` on Windows/Linux) or open the Command Palette → **Preferences: Color Theme** → select **Merino Light**.

---

## Color Palette · 核心色板

| Role / 视觉层级 | Hex / 色值 | Usage / 说明 |
| --- | --- | --- |
| Sidebar / 侧边栏 | `#eceef2` | Explorer, activity bar, recessed wells |
| Canvas & Panel / 外框与面板 | `#f6f7f9` | Title bar, status bar, panel, inactive tabs |
| Active Surface / 焦点工作面 | `#f8f9fb` | Active line highlight, sticky scroll, notebook output |
| Raised Surfaces / 浮层与弹窗 | `#fafbfc` | Command palette, suggestions, hovers, inline chat |
| Editor & Terminal / 编辑器与终端 | `#ffffff` | Code editor, integrated terminal, inputs |
| Hairlines / 边框细线 | `#e7e9eb` · `#d1d2d5` | 1px structural dividers and interactive outlines |
| Foreground / 主文字 | `#1f2328` | Primary charcoal ink for code and UI labels |
| Accent / 强调色 | `#0969da` · `#0667d8` | Cursor, active indicators, focus rings, primary actions |

---

## Recommended Setup · 推荐搭配

- **Font**: [Maple Mono NF CN](https://github.com/subframe7536/maple-font)
- **Icons**: [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) (folder color `#0969da`)

```jsonc
{
  "editor.fontFamily": "'Maple Mono NF CN', 'JetBrains Mono', monospace",
  "editor.fontLigatures": true,
  "workbench.iconTheme": "material-icon-theme",
  "material-icon-theme.folders.color": "#0969da"
}
```

---

## Feedback & Reviews · 反馈与评分

- **Enjoying Merino Light?** A quick [★★★★★ review on the Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light&ssr=false#review-details) helps more developers discover the theme.
- **Spotted a contrast or language token issue?** Open an issue on [GitHub Issues](https://github.com/amm10090/merino-light-vscode/issues) with your VS Code version, language, and a screenshot — fixes ship quickly.

---

## License

[MIT](LICENSE)
