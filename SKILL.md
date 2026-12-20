---
name: aetherwit-doc
description: Aetherwit A4 版式——把用户已有的内容套进纸感底色、细线栅格、衬线标题、品牌标志页眉的页面外壳，输出可打印的 HTML。内容一页放得下就一页，放不下自动拆成多页。只做排版，不改写、不扩写、不新增章节。Use when 用户想要 Aetherwit / 以太智创 的文档外观、A4 排版、把现有文字套版式，或要求“用这个版式 / 这个 logo 排版”处理内容。
---

# Aetherwit 版式

只做一件事：把用户给的内容放进 **A4 页面**（一页或多页，由内容量决定）。
不改写、不扩写、不总结、不新增章节；标题、段落、数字、顺序保持原样。
排版需要时，只允许做断行、对齐、字段拆分、分页这类不改变语义的调整。

## 产出

A4 HTML：CSS 与 logo 内联，双击可看，Chrome 打印即得 PDF。
不引入外部字体、图片或 JS。

## 硬规则

1. **内容零新增**：不写用户没给的句子，不补标题，不补结论。
2. **内容放不下就自动拆页**：默认一页；排到一页放不下时，在章节或板块的自然断点处拆到下一页，继续用同一套版式，不删减内容、不改写，也不为了塞进一页把字号压到 6.2pt 以下。每页各自保留页眉与页脚，页码写成 `01 / 0N`、`02 / 0N`……`0N / 0N`。
3. **结构沿用原文**：原文有几段就几段；原文没有的栏目不加。
4. **视觉只来自本 skill**：不改色、不加卡片、阴影、渐变或新图标。
5. **标志用官方文件**：不重绘、不拉伸、不换色。

## 文件

| 文件 | 用途 |
| --- | --- |
| `assets/boilerplate.html` | 起始页模板，替换占位文字即可；多页时复制 `.page` 块并更新页码 |
| `assets/aetherwit.css` | 唯一样式源，构建时整段内联进 `<style>` |
| `assets/logo.svg` | 官方标志（currentColor），内联到页眉 |
| `assets/logo-nearblack.svg` | 官方原文件：近黑，浅底 |
| `assets/logo-etherwhite.svg` | 官方原文件：Ether White，暗底 |
| `references/components.md` | 可用零件与现成 HTML 片段 |

## 页面结构

每页是一个 `section.page`：

```
.toprule        页眉：标志 + 章节标签
h1.title        用户标题（仅首页）
p.lead          用户导语（仅首页）
body blocks     用户正文：双栏 / 表格 / 列表 / 数字（可跨页续排）
.foot           页脚：文档名 + 页码 0N / 0M
```

除页眉页脚外，页面里**只出现用户提供的内容**。不要套用封面、目录、摘要、章节页等文档结构。

### 拆页规则

- 内容一页能放下：输出 1 页，页脚 `01 / 01`。
- 放不下：按内容的自然断点（章节、板块、表格行组）拆页，**不拆断单个段落、单个表格行或提示块**。
- 每页顶部重复相同的页眉结构（logo + 章节标签）；`.toprule` 不必每页都带大标题，续页直接从正文零件开始。
- 拆页处留正常页面底部留白，不为了填满把内容拉伸。
- 页码统一为 `两位当前页 / 两位总页数`，如 `02 / 06`、`06 / 06`。
- 不新增任何过渡页、分节页；多页之间只是内容自然延续。

## 视觉规格

- **页面**：A4 `210×297mm`，内边距 `19mm 19mm 17mm`，页脚距底 `9mm`。
- **底色**：纸 `#FBFAF7`，浅纸 `#F3F1EB`；暗色单页 `#12140F`。
- **文字**：墨 `#12140F`，次墨 `#3C4038`，弱 `#767A70`。
- **强调**：松绿 `#1E3D33`（正向 / 链接 / 数字），砖红 `#8C3B24`（负向 / 过去）。
- **细线**：`#D8D4C8`、`#E7E4DA`，线宽 `0.5–0.6pt`。
- **字体**：标题、数字、引文用 `var(--serif)`；正文、标签、表格用 `var(--sans)`。
  英文小标签全大写并加 `letter-spacing`。
- **分隔方式**：细线 + 留白。没有圆角、没有投影、没有渐变、没有色块卡片。

## 品牌标志

标志来自官方品牌库：
`github.com/finitein/aetherwit-assets` → `08-deliverables/releases/aw-logo-a1-final-r008-v001/lockups/`。
本 skill 内置该版本的 organic primary 横向组合（图形 + `AETHERWIT` 字标）。
更新时取该目录的 `aw-logo-a1-horizontal-nearblack-final-r008-v001.svg` 与 `aw-logo-a1-horizontal-etherwhite-final-r008-v001.svg`，再把颜色替换为 `currentColor` 生成 `logo.svg`。

- `assets/logo.svg`：官方几何，颜色改为 `currentColor`，供内联和深浅底切换。
- `assets/logo-nearblack.svg`：官方原文件，近黑 `#0A0B0D`。
- `assets/logo-etherwhite.svg`：官方原文件，Ether White `#F6F4F0`。

- **版本**：`aw-logo-a1-final-r008-v001`。organic contour 是主标识；标准几何版只用于 24px 以下、法务识别或工艺无法还原时，文档里不用。
- **比例**：`510:110`，只改宽度，不拉伸、不旋转、不拆图形与字标、不混用两种轮廓。
- **尺寸**：页眉用 `26–30mm`；印刷横向组合最小 `24mm`。
- **留白**：四边至少留 `1X`（X = 圆点直径），不压线、不贴边。
- **颜色**：只用近黑 `#0A0B0D` 或 Ether White `#F6F4F0`；不加描边、投影或发光。
- **暗色页**：`.dark .logo` 已设为 `#F6F4F0`。
- **格式**：只用 SVG。

## 可选零件

`references/components.md` 里是可用的零件：页眉、标题、导语、双栏、三列、数字格、表格、列表、提示块、引文、页脚、暗色单页。
按用户内容取用，顺序随原文；零件本身不携带任何示例文案。

## 容量与溢出

- 正文 `7.5–8.6pt`，最小不低于 `6.2pt`；标题 `18–28pt`。
- 表格每页 `4–6` 行为宜；超过 6 行可把后续行续排到下一页，不必压缩。
- 一页排满仍有内容：按拆页规则开新页，不压缩到 6.2pt 以下。
- 内容少时用留白或 `.mt-a` 压底，不拉伸字号、不加内容填满。

## 构建

1. 复制 `assets/boilerplate.html`。
2. 把 `assets/aetherwit.css` 放进 `<style>`；把 `assets/logo.svg` 内联到页眉。
3. 按原文顺序替换占位文字；删除用不到的零件，不新增零件。
4. 预排：把全部内容先放进第一页，量出溢出；若有溢出，把后面的内容块（按章节/板块/表格行组）依次移到新的 `section.page`，直到每页都不溢出；然后写出总页数并更新每页页脚 `0N / 0M`。
5. 检查溢出（浏览器控制台）：

   ```js
   [...document.querySelectorAll('.page')].map((p, i) => ({
     page: i + 1,
     overflow: p.querySelector('.pad').scrollHeight - p.querySelector('.pad').clientHeight
   }))
   ```

   所有页的 `overflow` 必须 `<= 0`（`> 0` 表示内容被 `overflow:hidden` 裁掉，需继续按第 4 步拆页）。
6. 导出 PDF（Windows）：

   ```powershell
   & "C:\Program Files\Google\Chrome\Application\chrome.exe" `
     --headless=new --disable-gpu --no-pdf-header-footer `
     --run-all-compositor-stages-before-draw --virtual-time-budget=2000 `
     --print-to-pdf="C:\path\output.pdf" "file:///C:/path/document.html"
   ```

   导出后核对 PDF 页数与 `.page` 数量一致。

## 常见错误

- 把示例里的占位文字当成要写的内容，补出一整篇文档。
- 为了“完整”新增摘要、目录、章节页、产品页。
- 改写标题、润色句子、补充数据。
- 内容放不下时硬塞到一页里裁掉，或把字号压到 6.2pt 以下。
- 拆页时把单个段落、单个表格行或提示块从中间切断。
- 拆页后忘记更新页码或忘记每页保留页眉页脚。
- 用封面模板替代用户标题，或给用户内容硬套章节。
- 新增圆角卡片、投影、渐变、第六种彩色。

## 交付前自检

- [ ] 每页恰好 `1` 个 `.page`，且每页 `overflow <= 0`
- [ ] 与原文逐句比对：没有新增、删改语义
- [ ] 页码 `0N / 0M` 连续且与总页数一致
- [ ] 标志为官方 SVG，比例与颜色正确
- [ ] 颜色只用了纸/墨/松绿/砖红
- [ ] PDF 已导出并看过，页数与 `.page` 数量一致
