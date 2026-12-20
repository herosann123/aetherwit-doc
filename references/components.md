# 版式零件

整份文档由若干 `section.page > .pad` 组成（内容一页放得下就一页，放不下自动拆页）；页脚 `.foot` 绝对定位在页面底部、位于 `.pad` 之外。
零件只是排版容器，本身不带文案；放进去的每一个字都应来自用户原文。

## 骨架

```html
<section class="page">
  <div class="pad">
    <div class="toprule" style="align-items:center">
      <svg class="logo" style="width:28mm; display:block" viewBox="0 0 510 110" ...>…</svg>
      <div class="sec">章节标签 <span style="opacity:.5">SECTION</span></div>
    </div>

    <h1 class="title">用户标题</h1>
    <p class="lead" style="margin-top:4mm">用户导语。</p>

    <!-- 正文零件：按原文顺序放 -->

  </div>
  <div class="foot"><div class="l">AETHERWIT · 文档名</div><div>01 / 01</div></div>
</section>
```

- 每页一个 `section.page`；单页页脚写 `01 / 01`，多页写 `0N / 0M`（如 `02 / 06`），拆页必须按章节/板块自然断点，不切段。
- `.toprule` 是页眉，`.foot` 是页脚，二者每页都不可省。

---

## 页眉（含标志）

```html
<div class="toprule" style="align-items:center">
  <svg class="logo" style="width:28mm; display:block" viewBox="0 0 510 110" ...>…</svg>
  <div class="sec">章节标签 <span style="opacity:.5">ENGLISH</span></div>
</div>
```

- 标志宽 `26–30mm`，与右侧标签垂直居中。
- 页眉上方是 `0.6pt` 墨线；不要加底色、加框。
- 标志文件用 `assets/logo.svg`；暗色页用 `.dark .logo` 自动变浅。

## 标题与导语

```html
<h1 class="title">标题</h1>
<p class="lead" style="margin-top:4mm">用户导语。</p>
```

- `.title` 默认 25pt 衬线；长标题可降到 `18–22pt`，建议不超过 2 行。
- `.lead` 9.6pt，`max-width:148mm`；不要为了凑字数补句。
- 原文没有导语就不放 `.lead`。

## 双栏：正文 + 事实

```html
<div class="two-col" style="margin-top:8mm">
  <div>
    <div class="blocks">
      <div class="block">
        <div class="bh"><span class="dot"></span><span class="t">小标题</span></div>
        <div class="bd">正文，<b>可加粗原文关键词</b>。</div>
      </div>
    </div>
  </div>

  <div>
    <div class="eyebrow" style="margin-bottom:3mm">字段 / INFO</div>
    <div class="dl">
      <div class="dl-row"><div class="k">字段</div><div class="v">值</div></div>
    </div>
  </div>
</div>
```

- 左栏 `1fr`，右栏固定 `62mm`；右栏放键值条目，6–8 行最稳。
- `.blocks` 里 2–4 个 `.block`；每个是一段原文，不要合并改写。
- 没有右侧字段时，删掉右栏，正文改单栏。

## 三列 / 数字格

```html
<div class="principles" style="margin-top:8mm">
  <div class="pr"><div class="n">01</div><div class="t">小标题</div><div class="d">原文。</div></div>
  <div class="pr"><div class="n">02</div><div class="t">小标题</div><div class="d">原文。</div></div>
  <div class="pr"><div class="n">03</div><div class="t">小标题</div><div class="d">原文。</div></div>
</div>

<div class="factgrid" style="margin-top:8mm">
  <div class="fact"><div class="n">04</div><div class="t">标题</div><div class="d">说明</div></div>
  <div class="fact"><div class="n">03</div><div class="t">标题</div><div class="d">说明</div></div>
  <div class="fact"><div class="n">0<small>次</small></div><div class="t">标题</div><div class="d">说明</div></div>
  <div class="fact"><div class="n">1<small>条</small></div><div class="t">标题</div><div class="d">说明</div></div>
</div>
```

- `principles` 固定 3 列；`factgrid` 固定 4 列。原文数量不匹配时，改用普通表格或列表，不硬塞。
- 数字必须来自原文；不要为了填格补数。

## 表格

```html
<table class="cap" style="margin-top:7mm">
  <thead><tr>
    <th style="width:40mm">列</th><th style="width:60mm">列</th><th>列</th>
  </tr></thead>
  <tbody>
    <tr>
      <td class="c1">主标签<span>ENGLISH</span></td>
      <td>原文</td>
      <td class="c3">原文，可<b>加粗</b></td>
    </tr>
  </tbody>
</table>
```

- 单页 4–6 行；超过 6 行说明内容不适合一页，报告用户。
- 列宽用 `<th style="width:...">` 控制；总宽固定，剩余列自动分配。
- 表格只搬运原文，不新增行、不补结论列。

## 列表 / 要点

```html
<ul style="margin:6mm 0 0; padding-left:5mm; font-size:8.2pt; line-height:2; color:var(--ink-2)">
  <li>原文条目一。</li>
  <li>原文条目二。</li>
</ul>
```

- 适合原文本身就是列表的内容；不要为了“好读”把段落改成条目。
- 需要小标题 + 说明时用 `.block`，不要新造卡片。

## 提示块

```html
<div class="note"><b>强调：</b>原文中的提示或结论。</div>
```

- 浅纸底 + 左侧细线；只在原文有强调句时使用。
- 放在页尾时加 `.mt-a` 压到底部。

## 引文

```html
<div class="pullquote">原文引用。<span class="src">— 来源</span></div>
```

- 衬线 11pt；适合原文中的整句引用或客户原话。
- 不要自己写金句。

## 页脚

```html
<div class="foot"><div class="l">AETHERWIT · 文档名</div><div>01 / 01</div></div>
```

- 左侧文档名用用户提供的名称；右侧固定 `01 / 01`。
- 页脚上方有 `0.5pt` 浅线，不要改位置。

## 暗色单页（可选）

整页反色只需要在 `section` 上加 `dark`：

```html
<section class="page dark">
  <div class="pad">
    <div class="toprule" style="border-top-color:#2E322A; align-items:center">
      <svg class="logo" style="width:28mm; display:block" viewBox="0 0 510 110" ...>…</svg>
      <div class="sec">章节标签</div>
    </div>
    <!-- 与浅色页相同的零件；文字颜色由 .dark 接管 -->
  </div>
  <div class="foot"><div class="l">AETHERWIT · 文档名</div><div>01 / 01</div></div>
</section>
```

- 只有用户明确要深色时才用；不要自行把内容页变暗。
- 暗色页里的标志由 `.dark .logo` 自动变成 `#F6F4F0`。

## 单页容量

- 可用高度约 `261mm`（297 − 19 − 17）。
- 标题 + 导语约占 `30–40mm`，页脚占 `12mm`，正文剩余约 `210mm`。
- 正文 `7.5–8.6pt`；表格 4–6 行；双栏右栏 6–8 行。
- 放不下就停：报告用户，不自动加页、不缩到 6pt 以下、不删改原文。
