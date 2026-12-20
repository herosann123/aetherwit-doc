# aetherwit-doc

Aetherwit（以太智创）A4 版式 Agent Skill：把用户已有的内容套进纸感底色、细线栅格、衬线标题、品牌标志页眉的页面外壳，输出可打印的 HTML。内容一页放得下就一页，放不下自动拆成多页。

只做排版，不改写、不扩写、不新增章节。

## 内容

| 文件 | 用途 |
| --- | --- |
| `SKILL.md` | Skill 定义：硬规则、视觉规格、构建与自检流程 |
| `assets/boilerplate.html` | 起始页模板，替换占位文字即可；多页时复制 `.page` 块 |
| `assets/aetherwit.css` | 唯一样式源，构建时整段内联进 `<style>` |
| `assets/logo.svg` | 官方标志（`currentColor`），内联到页眉 |
| `assets/logo-nearblack.svg` | 官方原文件：近黑，浅底 |
| `assets/logo-etherwhite.svg` | 官方原文件：Ether White，暗底 |
| `references/components.md` | 可用零件与现成 HTML 片段 |

## 安装

把整个目录放进 Agent Skills 目录即可：

```bash
# Claude Code / 通用 skills 目录
cp -r aetherwit-doc ~/.claude/skills/
```

或直接把仓库克隆到该目录：

```bash
git clone https://github.com/herosann123/aetherwit-doc.git ~/.claude/skills/aetherwit-doc
```

## 使用

在会话中提出「用 aetherwit-doc 版式把这页内容排版」或直接 `/aetherwit-doc`，提供原文内容即可得到 A4 HTML（一页或多页）；Chrome 打印（或 headless `--print-to-pdf`）即得 PDF。

## 设计要点

- 页面：A4 `210×297mm`，内边距 `19mm 19mm 17mm`
- 底色：纸 `#FBFAF7` / 浅纸 `#F3F1EB`；暗色单页 `#12140F`
- 文字：墨 `#12140F`、次墨 `#3C4038`、弱 `#767A70`
- 强调：松绿 `#1E3D33`、砖红 `#8C3B24`
- 分隔：细线 + 留白；无圆角、无投影、无渐变、无色块卡片

## 品牌标志

标志来自官方品牌库 `finitein/aetherwit-assets`，版本 `aw-logo-a1-final-r008-v001`，比例 `510:110`，只用 SVG，不重绘、不拉伸、不换色。
