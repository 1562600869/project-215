# Breadcrumb 面包屑导航组件 — 使用文档

## 概述

`.breadcrumb` 是一个纯 CSS 实现的面包屑导航组件，无需任何 JavaScript 依赖。它提供灵活的分隔符样式、当前页高亮以及响应式省略能力，适用于多级页面路径导航。

---

## 基本用法

### HTML 结构

使用 `<nav>` 包裹 `<ol>` 列表，配合 `aria-label` 提升可访问性：

```html
<nav aria-label="breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="#">首页</a></li>
    <li class="breadcrumb-item"><a href="#">产品</a></li>
    <li class="breadcrumb-item active" aria-current="page">详情</li>
  </ol>
</nav>
```

### 核心类名

| 类名 | 说明 |
|---|---|
| `.breadcrumb` | 容器，应用在 `<ol>` 元素上 |
| `.breadcrumb-item` | 每一个导航层级项 |
| `.active` | 标记当前页（最后一项） |

---

## 分隔符样式

分隔符通过 CSS `::before` 伪元素实现，默认使用斜杠 `/`。可通过在 `.breadcrumb` 容器上添加修饰类切换为不同样式：

| 类名 | 分隔符 | 示例效果 |
|---|---|---|
| *(默认)* | `/` | 首页 / 产品 / 详情 |
| `.breadcrumb--arrow` | `›` | 首页 › 产品 › 详情 |
| `.breadcrumb--chevron` | `»` | 首页 » 产品 » 详情 |
| `.breadcrumb--dot` | `•` | 首页 • 产品 • 详情 |
| `.breadcrumb--pipe` | `\|` | 首页 \| 产品 \| 详情 |

### 用法示例

```html
<!-- 箭头分隔符 -->
<ol class="breadcrumb breadcrumb--arrow">
  ...
</ol>

<!-- 圆点分隔符 -->
<ol class="breadcrumb breadcrumb--dot">
  ...
</ol>
```

### 自定义分隔符

如需自定义分隔符，覆写 `::before` 伪元素的 `content` 属性即可：

```css
.breadcrumb--custom .breadcrumb-item + .breadcrumb-item::before {
  content: "~";
  color: #adb5bd;
  padding: 0 10px;
}
```

---

## 当前页高亮

在最后一项的 `<li>` 上添加 `.active` 类来标识当前页面：

```html
<li class="breadcrumb-item active" aria-current="page">当前页</li>
```

### 效果说明

- **颜色**：当前页文字变为灰色（`#6c757d`），与可点击的蓝色链接形成视觉区分。
- **交互**：`.active` 项默认设置 `pointer-events: none`，表明该页已在当前位置。
- **可访问性**：配合 `aria-current="page"` 属性，屏幕阅读器能正确播报当前页。

---

## 响应式省略

当导航层级较多时，在窄屏设备（视口宽度 ≤ 600px）下可对中间层级的文本进行省略处理，保留首尾两项完整显示。

### 用法

在需要省略的中间项上添加 `.breadcrumb-item--ellipsis` 类：

```html
<ol class="breadcrumb">
  <li class="breadcrumb-item"><a href="#">首页</a></li>
  <li class="breadcrumb-item breadcrumb-item--ellipsis">
    <a href="#">非常长的分类名称</a>
  </li>
  <li class="breadcrumb-item breadcrumb-item--ellipsis">
    <a href="#">另一个很长的子分类</a>
  </li>
  <li class="breadcrumb-item active" aria-current="page">当前页</li>
</ol>
```

### 行为说明

- **宽屏（> 600px）**：所有层级正常完整显示，自动换行。
- **窄屏（≤ 600px）**：标记了 `.breadcrumb-item--ellipsis` 的中间项宽度被限制为 `max-width: 80px`，超出部分以省略号（`...`）截断。首项和末项保持完整可见。

---

## 可访问性（A11y）

- 使用 `<nav>` 元素并添加 `aria-label="breadcrumb"` 标明导航区域用途。
- 使用有序列表 `<ol>` 表达层级顺序。
- 在当前页项上添加 `aria-current="page"`。
- 分隔符由 CSS 伪元素生成，不会出现在屏幕阅读器的朗读内容中。

---

## CSS 变量与主题定制

组件中的关键值均可通过覆写 CSS 属性进行主题定制：

| 属性 | 默认值 | 说明 |
|---|---|---|
| `font-size` | `14px` | 导航文字大小 |
| `padding` | `12px 16px` | 容器内边距 |
| `background-color` | `#f8f9fa` | 背景色 |
| `border-radius` | `6px` | 圆角大小 |
| 链接色 `a { color }` | `#0d6efd` | 可点击项颜色 |
| 活跃色 `.active` | `#6c757d` | 当前页文字颜色 |

### 暗色主题示例

```css
.breadcrumb {
  background-color: #2d3748;
}
.breadcrumb-item a {
  color: #63b3ed;
}
.breadcrumb-item.active {
  color: #a0aec0;
}
.breadcrumb-item + .breadcrumb-item::before {
  color: #718096;
}
```

---

## 浏览器兼容性

| 浏览器 | 版本 |
|---|---|
| Chrome | ≥ 49 |
| Firefox | ≥ 52 |
| Safari | ≥ 10 |
| Edge | ≥ 79 |

组件仅使用了 Flexbox、CSS 伪元素和媒体查询，无需 CSS Grid 或其他现代特性，兼容性良好。
