
# 前端学习：HTML  
#学习笔记 #HTML #前端开发 #Obsidian

---

> ## 前言
> 学习使用 **IDE ==Trae==**  
> 合理使用自动补全（Tab），比如 `! + Tab` = HTML 的基本框架  
> 
> ```html
> <!DOCTYPE html>
> <html lang="en">
> <head>
>   <meta charset="UTF-8" />
>   <meta name="viewport" content="width=device-width, initial-scale=1.0" />
>   <title>Document</title>
> </head>
> <body></body>
> </html>
> ```
> 本人在制作微信小程序和 Web 网站时遇到困难，AI 很难给出和我相同想法的内容，故学习此篇作为“前端三件套”之一的 **HTML 学习笔记**，仅作参考。  
> 学习来源：B 站 **pink 老师**  
> [# 2025 版 pink 老师最新 AI+前端入门教程](https://www.bilibili.com/video/BV1MvaVzUEuz/?spm_id_from=333.788.player.switch&vd_source=f4477d78dfe7abdf53d3985e58feed45&p=11)

---

## 📘 核心概念
**HTML（HyperText Markup Language）** 是用“标签（tag）”描述网页结构与语义的标记语言。  
浏览器读取 HTML，结合 **CSS**（表现）与 **JavaScript**（交互）渲染出页面。

**关键术语**：  
- **元素（element）**：由开始标签、内容、结束标签组成，例如 `<p>段落</p>`。  
- **属性（attribute）**：写在开始标签上，为元素提供附加信息，如 `<img src="a.png" alt="说明">`。  
- **语义化（semantic）**：选择能表达内容含义的标签（如 `<header>、<main>、<article>`），利于可访问性与 SEO。  

```mermaid
graph TD
A[HTML] --> B[结构]
A --> C[语义]
A --> D[可访问性/SEO]
B --> E[元素/标签]
C --> F[语义化标签]
D --> G[辅助技术/搜索引擎]
````

---

## 💡 重点与难点

- **文档骨架必须正确**：`<!DOCTYPE html>` + `<html lang> + <head> + <body>`。
    
- **语义优先**：能用 `<h1>~<h6>` 就不用纯样式加粗；能用 `<nav>` 就别用一堆 `<div>`。
    
- **可访问性**：图片 `alt`、表单 `label for`、标题层级不跳级。
    
- **路径/资源引用**：相对路径、绝对路径、根路径要分清（见“10-路径分类”）。
    
- **调试**：学会用浏览器开发者工具（Elements、Network、Console）。
    

---

## 🧩 应用示例

### 页面基础骨架 + 语义化区块

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>学习笔记 · HTML</title>
  <meta name="description" content="前端入门：HTML 基础、语义化、常用标签与调试">
</head>
<body>
  <header>
    <h1>前端学习：HTML</h1>
    <nav>
      <a href="#intro">简介</a>
      <a href="#modules">课程路线</a>
    </nav>
  </header>

  <main id="intro">
    <article>
      <h2>为什么学习 HTML？</h2>
      <p>HTML 是网页的骨架，配合 CSS+JS 构建完整的前端应用。</p>
    </article>
    <aside>
      <p><strong>提示：</strong>用语义化标签可提升可访问性与 SEO。</p>
    </aside>
  </main>

  <footer>
    <small>© 2025 学习记录</small>
  </footer>
</body>
</html>
```

---

## 🔁 延伸学习

- [[CSS 基础]]：选择器、盒模型、Flex/Grid 布局
    
- [[JavaScript 入门]]：DOM 操作、事件、模块化
    
- MDN 文档：推荐查询 **特定标签/属性** 的权威说明
    
- 可访问性（a11y）：`aria-*` 属性、键盘导航、对比度检查
    

---

## 🧠 自我总结
- HTML 负责“结构与语义”，写清楚骨架，比什么都重要。
    
- **复习提示**：尝试只用语义化标签重构一个新闻首页；检查是否存在跳级标题、缺失 `alt` 的图片、错误嵌套等问题。
---

# 课程路线与要点（00~10）

> 说明：以下每一小节都给出 **核心概念** → **重点/误区** → **上手示例** → **延伸** → **一句话总结**，便于 Obsidian 持续维护与复习。

---

## 00 — 本套课程安排导读视频

**核心概念**：明确学习目标与产出（能独立编写语义化 HTML 页面，掌握调试流程）。  
**重点/误区**：

- 误把“会写标签”当成“会前端”；应同步理解**语义**与**可访问性**。  
    **上手示例**：为本仓库/库（Obsidian Vault）创建 `README` 风格首页，用 `<section>` 分块。  
    **延伸**：为每次课添加“练习区”与“错误库（bug log）”。  
    **一句话总结**：**以产出为导向，搭建可迭代的学习笔记结构。**
    

---

## 01 — TraeAI 编辑器介绍和安装

**核心概念**：IDE/编辑器用于**高效编码**与**错误定位**。  
**重点/误区**：

- 不要依赖“黑箱补全”，要理解补全产物。
    
- 配置文件编码为 UTF-8，避免中文乱码。  
    **上手示例**：
    
- 在 Trae 中新建 `index.html`，输入 `!` 后按 **Tab**，生成 HTML5 骨架；保存为 UTF-8。  
    **延伸**：安装 HTML/Emmet/格式化/Live Server 等扩展（若支持）。  
    **一句话总结**：**工具帮你快，但理解让你准。**
    

---

## 02 — 谷歌浏览器安装和调试工具

**核心概念**：Chrome DevTools 是前端必备调试器。  
**重点/误区**：

- 仅看 Console 报错不够，需同时检查 Elements/Network。
    
- 记得勾选 “Disable cache（Network）” 观察资源更新。  
    **上手示例**：
    
- `Ctrl+Shift+I` 打开开发者工具，审查一个 `<img>` 的计算样式、网络状态码。  
    **延伸**：学习 `Lighthouse` 生成性能与可访问性报告。  
    **一句话总结**：**会看 DevTools，问题就解决一半。**
    

---

## 03 — HTML 初体验 & 常用配置设置

**核心概念**：文档声明、语言、字符集与视口。  
**重点/误区**：

- `<!DOCTYPE html>` 标明 HTML5；`<html lang="zh-CN">` 影响朗读与搜索。
    
- `<meta charset="UTF-8">` 与 `<meta name="viewport">` 对移动端重要。  
    **上手示例**：
    

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>配置示例</title>
</head>
<body>页面 OK</body>
</html>
```

**延伸**：`<meta name="description">`、`<meta name="robots">`。  
**一句话总结**：**先把“头”理清，页面渲染更稳定。**

---

## 04 — HTML 简介以及 HTML 文档

**核心概念**：元素、标签、属性；块级/行内/可替换元素。  
**重点/误区**：

- 正确嵌套：块容器中放内联可行，但 `<p>` 内不应直接放块级元素。  
    **上手示例**：
    

```html
<h1>标题</h1>
<p>段落中可以包含 <strong>强调</strong> 与 <em>语气</em>。</p>
```

**延伸**：了解自闭合元素（`<img/>`、`<meta/>`），虽然 HTML5 不强制闭合斜杠。  
**一句话总结**：**理解元素结构与嵌套规则是写对 HTML 的前提。**

---

## 05 — 标签关系以及 AI 工具排错

**核心概念**：**父子（嵌套）**、**兄弟（并列）**、**后代**关系。  
**重点/误区**：

- 错误示例：`<p><div>…</div></p>`（非法嵌套）。
    
- 让 AI 协助时，**提供最小可复现代码** 与 **期望渲染**，能大幅提升准确率。  
    **上手示例**：
    

```html
<ul>
  <li>父：ul</li>
  <li>子：li</li>
</ul>
```

**延伸**：配合 DevTools 观察 DOM 树关系。  
**一句话总结**：**明确层级 + 最小复现，AI 才能高效排错。**

---

## 06 — 标题和段落标签以及语义化介绍

**核心概念**：`<h1>~<h6>` 表示文档层级，`<p>` 表示段落；只在 **视觉** 上加粗 ≠ 语义上是标题。  
**重点/误区**：

- 页面应有且仅有一个主标题（通常 `<h1>`）；层级不要跳级。  
    **上手示例**：
    

```html
<h1>文章主标题</h1>
<h2>章节一</h2>
<p>段落文本。</p>
<h3>小节</h3>
```

**延伸**：搭配 `<section>`、`<article>`、`<nav>`、`<aside>`。  
**一句话总结**：**标题层级是文档大纲，利于读者与搜索引擎。**

---

## 07 — 强调重要性标签以及注释标签

**核心概念**：

- `<strong>` 表示**重要性**；`<em>` 表示**语气/语调**；二者都可能影响屏幕阅读器读法。
    
- 注释：`<!-- 说明文本，不会渲染 -->`。  
    **重点/误区**：
    
- 视觉加粗/斜体用 CSS；**语义强调**用 `<strong>/<em>`。  
    **上手示例**：
    

```html
<p>本条款 <strong>必须</strong> 遵守，否则将 <em>可能</em> 产生影响。</p>
<!-- 这是开发备注，不会在页面显示 -->
```

**延伸**：`<mark>` 高亮、`<small>`、`<cite>`、`<abbr>`。  
**一句话总结**：**把“强调的意义”交给 HTML，把“怎么展示”交给 CSS。**

---

## 08 — 元素分类

**核心概念**：

- **块级元素**：独占一行，如 `<div>、<section>、<p>、<h1>`。
    
- **行内元素**：不换行，如 `<span>、<a>、<em>、<strong>`。
    
- **可替换元素**：由外部资源替换，如 `<img>、<video>、<input>`。  
    **重点/误区**：
    
- 行内元素中不应包含块级元素（HTML5 有例外，但遵循常规更安全）。  
    **上手示例**：
    

```html
<div>块级</div><div>块级</div>
<span>行内1</span><span>行内2</span>
<img src="logo.png" alt="Logo" />
```

**延伸**：结合 CSS 的 `display` 可改变展示流（非改变语义）。  
**一句话总结**：**“语义分类”与“展示方式”要分清。**

---

## 09 — 图像标签以及常见格式

**核心概念**：

- `<img src alt width height loading>`
    
- 常见格式：`PNG`（透明/无损）、`JPG/JPEG`（照片/有损）、`GIF`（动图/色少）、`SVG`（矢量/可缩放）、`WebP`（高压缩）。  
    **重点/误区**：
    
- 必写 `alt`；为避免布局抖动可写 `width/height` 或用 CSS 预留尺寸。
    
- 大图请压缩，`loading="lazy"` 延迟加载。  
    **上手示例**：
    

```html
<img
  src="/assets/avatar.webp"
  alt="作者头像"
  width="160"
  height="160"
  loading="lazy"
/>
```

**延伸**：`<picture>` 与 `srcset/sizes` 实现响应式图像。  
**一句话总结**：**选对格式 + 提供替代文本 + 控制体积。**

---

## 10 — 路径分类

**核心概念**：

- **相对路径**：相对当前文档，如 `./img/a.png`、`../assets/a.png`。
    
- **绝对路径（站内）**：以站点根 `/` 开头，如 `/img/a.png`。
    
- **URL 绝对路径（跨域）**：`https://example.com/img/a.png`。  
    **重点/误区**：
    
- 本地开发与部署路径可能不同；打包/静态资源路径要统一策略。  
    **上手示例**：
    

```html
<!-- 相对路径（同目录） -->
<img src="./logo.png" alt="Logo" />
<!-- 返回上一层 -->
<img src="../images/banner.jpg" alt="Banner" />
<!-- 站点根路径 -->
<img src="/assets/hero.svg" alt="Hero" />
<!-- 完整 URL -->
<img src="https://cdn.example.com/img/pic.webp" alt="CDN 图像" />
```

**延伸**：了解构建工具的 `publicPath`/`base` 配置（如 Vite、Webpack）。  
**一句话总结**：**路径写错，资源必挂；先画目录树再引用。**

---

## 🧩 复习清单（速查）

-  写出标准 HTML5 骨架与常用 `<meta>`。
    
-  为页面建立清晰的 **标题层级** 与语义化区块。
    
-  图片均含 `alt` 且控制尺寸/体积。
    
-  能使用 DevTools 定位结构/网络/性能问题。
    
-  清楚相对/绝对/URL 路径差异与应用场景。
    

---
