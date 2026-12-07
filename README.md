# SWUFE Beamer 模板

西南财经大学（SWUFE）LaTeX Beamer 演示文稿模板，基于 `ctexbeamer` 与 **LuaLaTeX** 构建，采用 16:9 宽屏比例、官方 VI 标准西财蓝（`#0068B7`）、无衬线中文正文与专门的 OpenType 数学字体，内置 **3 套风格**与 **2 种强调色**，一行参数即可切换。

## 风格预览

| Minimal（现代极简风） | Classic（经典答辩风） | Hybrid（仪式感封面 + 极简正文） |
| :---: | :---: | :---: |
| ![minimal](preview/cover_minimal.png) | ![classic](preview/cover_classic.png) | ![hybrid](preview/cover_hybrid.png) |

## 快速开始

### 环境要求

- TeX 发行版（TeX Live / MiKTeX），使用 **LuaLaTeX** 编译（项目已内置 `.latexmkrc`）
- 所需字体已全部内置于 `fonts/` 目录，开箱即用，无需额外安装系统字体：
  - 正文：`Noto Sans`、`Noto Sans CJK SC`
  - 等宽：`Noto Sans Mono CJK SC`
  - 数学：`Libertinus Math`（默认，也可通过 `mathfont` 切换系统已安装的其他 OpenType 数学字体）

### 编译命令

```bash
latexmk main.tex
```

编译生成的 PDF 默认输出在 `build/main.pdf`。

## 宏包选项

在 `main.tex` 中通过 `\usepackage[...]{swufebeamer}` 配置：

```latex
\usepackage[style=minimal, accent=gold, mathfont=Libertinus Math]{swufebeamer}
```

| 参数 | 可选值 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `style` | `minimal` \| `classic` \| `hybrid` | `minimal` | 切换三套整体视觉风格 |
| `accent` | `gold` \| `red` | `gold` | 默认强调色（暖金 `#C59638` / 砖红 `#B83B3B`） |
| `mathfont` | 任意已安装的 OpenType 数学字体 | `Libertinus Math` | 如 `TeX Gyre Termes Math`、`TeX Gyre Pagella Math`、`Latin Modern Math` |
| `sectionpage` | `true` \| `false` | `true` | 是否在每个 `\section{}` 前自动生成章节过渡页 |

## 常用组件

- **封面与致谢页**：
  - `\maketitlepage`：自动生成无页码封面页
  - `\swufecovertext{自定义短句}`：自定义 `hybrid` 风格封面左上角短句（默认「经世济民 · 孜孜以求」）
  - `\makethankspage[副标题]{联系方式}`：生成居中致谢页
- **扁平卡片环境**：
  - `block`（西财蓝）、`alertblock`（跟随 `accent` 选项）、`goldblock`（暖金）、`redblock`（砖红）
- **行内高亮与标签**：
  - 高亮：`\bluehl{...}`、`\goldhl{...}`、`\redhl{...}`、`\accenthl{...}`
  - 标签：`\bluetag{...}`、`\goldtag{...}`、`\redtag{...}`
- **表格辅助**：
  - 支持 `booktabs` 三线表、`swufeGoldBg` 浅暖金高亮行，以及 `\tabnote{...}` 统一表注样式

## 目录结构

```text
.
├── main.tex          # 主模板入口与通用示例
├── swufebeamer.sty   # 主题样式宏包
├── .latexmkrc        # LuaLaTeX 编译配置
├── fonts/            # 内置字体文件（开箱即用）
├── logo/             # 西南财经大学校徽素材
└── preview/          # 三套风格的封面预览图
```
