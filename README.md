<div align="center">

<img src="icon.png" width="84" alt="Merino Light" />

# Merino Light

**清澈克制的冷灰浅色 VS Code 主题**

*A crisp, cool-neutral light theme for Visual Studio Code with layered slate UI surfaces, semantic syntax highlighting, and a calibrated 16-color terminal palette.*

[![VS Marketplace](https://flat.badgen.net/vs-marketplace/v/HUAYANGTIAN.merino-light?label=VS%20Marketplace&color=0969da&labelColor=1f2328)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light)
[![Installs](https://flat.badgen.net/vs-marketplace/i/HUAYANGTIAN.merino-light?label=Installs&color=1a7f37&labelColor=1f2328)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light)
[![VS Code](https://flat.badgen.net/badge/VS%20Code/%5E1.60.0/0969da?labelColor=1f2328)](https://code.visualstudio.com/)
[![License](https://flat.badgen.net/badge/License/MIT/696d71?labelColor=1f2328)](LICENSE)

<br />

<img src="assets/preview.png" alt="Merino Light preview in Visual Studio Code" width="100%" />

</div>

---

## 特性 · Highlights

- **五阶冷灰界面分层**：从内凹侧边栏（`#eceef2`）到主画布（`#f6f7f9`）、浮层卡片（`#fafbfc`）再到纯白代码与终端区（`#ffffff`），用细腻明度阶梯和 1px 细线取代厚重阴影。
- **高对比度代码可读性**：深炭墨主文字（`#1f2328`）与钴蓝主强调色（`#0969da`），搭配完整的语义高亮与 6 色括号配对，白底长时间阅读依然清晰舒适。
- **完整终端色板**：内置为浅色画布校准的 16 色 ANSI 终端配色，编辑器与集成终端视觉完全统一。
- **纯粹轻量**：仅包含颜色主题定义，无任何后台脚本或运行时依赖，零性能开销。

---

## 安装 · Installation

### 方式一：扩展商店（推荐）

在 VS Code 扩展面板（`⇧⌘X` / `Ctrl+Shift+X`）中搜索 **Merino Light** 并点击安装，或直接访问 [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light)。

### 方式二：快速打开 / 命令行

在 VS Code 中按 `⌘P`（Windows / Linux 按 `Ctrl+P`）打开快速命令框，粘贴并回车：

```text
ext install HUAYANGTIAN.merino-light
```

或通过终端命令行安装：

```sh
code --install-extension HUAYANGTIAN.merino-light
```

### 启用主题 · Activate

1. 打开命令面板（`⇧⌘P` / `Ctrl+Shift+P`），输入 **Preferences: Color Theme**（或直接按 `⌘K ⌘T` / `Ctrl+K Ctrl+T`）。
2. 在列表中选择 **Merino Light** 即可生效。

---

## 核心色板 · Color Palette

| 视觉层级 / Role | 色值 / Hex | 说明 / Usage |
| --- | --- | --- |
| 侧边栏 / Sidebar | `#eceef2` | 文件资源管理器与活动栏 |
| 外框与面板 / Canvas & Panel | `#f6f7f9` | 标题栏、状态栏、底部面板与非激活标签 |
| 焦点工作面 / Active Surface | `#f8f9fb` | 当前行高亮、粘性滚动与次级画布 |
| 浮层与弹窗 / Raised Surfaces | `#fafbfc` | 命令面板、补全菜单、悬浮提示与通知 |
| 编辑器与终端 / Editor & Terminal | `#ffffff` | 代码画布、集成终端与输入框 |
| 边框细线 / Hairlines | `#e7e9eb` · `#d1d2d5` | 1px 结构分隔线与交互控件轮廓 |
| 主文字 / Foreground | `#1f2328` | 默认正文、代码与界面标题 |
| 强调色 / Accent | `#0969da` · `#0667d8` | 光标、激活指示条、主按钮与焦点边框 |

---

## 推荐搭配 · Recommended Setup

搭配以下字体与图标主题，可获得更完整的视觉体验：

- **字体**：[Maple Mono NF CN](https://github.com/subframe7536/maple-font)
- **图标**：[Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)（建议将文件夹色设为 `#0969da`）

```jsonc
{
  "editor.fontFamily": "'Maple Mono NF CN', 'JetBrains Mono', monospace",
  "editor.fontLigatures": true,
  "workbench.iconTheme": "material-icon-theme",
  "material-icon-theme.folders.color": "#0969da"
}
```

---

## 反馈 · Feedback

如果在使用中遇到配色对比度问题、特定语言的语法高亮异常或改进建议，欢迎前往 [GitHub Issues](https://github.com/amm10090/merino-light-vscode/issues) 反馈，附带 VS Code 版本、编程语言和截图会更便于定位。

---

## License

[MIT](LICENSE)
