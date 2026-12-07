# SWUFE Beamer 模板

西南财经大学 LaTeX Beamer 演示文稿模板，基于 `ctexbeamer` 与 **LuaLaTeX** 构建，采用 16:9 宽屏比例、官方 VI 标准西财蓝 `#0068B7`、无衬线中文正文与 OpenType 数学字体，内置 **3 套风格**与 **2 种强调色**，一行参数即可切换。

## 风格预览

| Minimal | Classic | Hybrid |
| :---: | :---: | :---: |
| ![minimal](preview/cover_minimal.png) | ![classic](preview/cover_classic.png) | ![hybrid](preview/cover_hybrid.png) |

## PowerPoint 模板

下载 [Minimal](powerpoint/SWUFE-Minimal.potx)、[Classic](powerpoint/SWUFE-Classic.potx) 或 [Hybrid](powerpoint/SWUFE-Hybrid.potx)。三份 `.potx` 均为 16:9，采用默认暖金强调色，各包含 8 张示例幻灯片和 7 种可复用版式。

- 用 PowerPoint 打开模板，编辑后保存为 `.pptx`。可在「开始 → 新建幻灯片」选择封面、章节过渡、标题与正文、卡片与强调色、公式与图片、三线表或致谢版式。
- 可直接编辑示例文字、表格和公式，并通过图片占位符插入图片。校徽、固定页眉页脚和装饰色条可在「视图 → 幻灯片母版」中调整。为尽量保持原排版，可安装 `fonts/` 中的 Noto Sans 和 Noto Sans CJK SC。
- 正文页使用 PowerPoint 自动页码，按整份演示文稿的顺序显示。章节调整后，可手动同步目录和导航。

## 快速开始

### 环境要求

- TeX 发行版推荐 TeX Live 或 MiKTeX，使用 **LuaLaTeX** 编译，项目已内置 `.latexmkrc`
- 所需字体已全部内置于 `fonts/` 目录，开箱即用，无需额外安装系统字体：
  - 正文：`Noto Sans`、`Noto Sans CJK SC`
  - 等宽：`Noto Sans Mono CJK SC`
  - 数学：默认 `Libertinus Math`，也可通过 `mathfont` 切换系统已安装的其他 OpenType 数学字体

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
| `accent` | `gold` \| `red` | `gold` | 暖金 `#C59638` 或砖红 `#B83B3B` |
| `mathfont` | 任意已安装的 OpenType 数学字体 | `Libertinus Math` | 如 `TeX Gyre Termes Math`、`TeX Gyre Pagella Math`、`Latin Modern Math` |
| `sectionpage` | `true` \| `false` | `true` | 是否在每个 `\section{}` 前自动生成章节过渡页 |

## 常用组件

- **封面与致谢页**：
  - `\maketitlepage`：自动生成无页码封面页
  - `\swufecovertext{自定义短句}`：自定义 `hybrid` 风格封面左上角短句，默认为「经世济民 · 孜孜以求」
  - `\makethankspage[副标题]{联系方式}`：生成居中致谢页
- **扁平卡片环境**：
  - `block` 为西财蓝，`alertblock` 跟随 `accent` 选项，`goldblock` 为暖金，`redblock` 为砖红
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
├── fonts/            # 内置字体文件
├── logo/             # 西南财经大学校徽素材
├── powerpoint/       # 三套 PowerPoint 模板
└── preview/          # 三套风格的封面预览图
```
