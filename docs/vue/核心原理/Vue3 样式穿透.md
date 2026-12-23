# Vue 3 样式穿透：:deep() / :slotted() / :global() 与 scoped

> 📖 官方文档：[SFC CSS 功能](https://cn.vuejs.org/api/sfc-css-features.html)

## 一、概述

`<style scoped>`（局部样式）会让一段 CSS **只作用于当前组件**，不污染页面上的其他元素——这是 Vue 单文件组件（SFC）避免样式冲突的默认手段。

但它同时带来一个新问题：**样式出不去**。想给子组件内部元素、插槽传入的内容、甚至 `body` 设置样式时，scoped 样式默认全部失效。为此 Vue 3 提供了三个写在 scoped 块里的**伪类函数**，用来精确控制样式的作用边界：

| 伪类 | 作用方向 | 一句话说明 |
| :--- | :--- | :--- |
| `:deep()` | 向内穿透 | 让 scoped 样式作用于**子组件内部**的元素 |
| `:slotted()` | 作用于插槽 | 让 scoped 样式作用于**插槽传入的内容** |
| `:global()` | 向外放开 | 让某条规则脱离 scoped，成为**全局样式** |

它们不是新语法糖，而是编译器的改写指令：编译后各自变成一段普通的 CSS 选择器（见第二、三章的编译结果）。所以 `:deep()` 这些伪类**只在 `<style scoped>` 里有意义**，写在普通 `<style>` 块里会原样输出给浏览器，浏览器不认识它们，规则会失效。

## 二、scoped 的工作原理

scoped 不是浏览器能力，而是 **Vue 编译器（`@vue/compiler-sfc`）在构建阶段**对代码做的字符串改写。理解改写规则，后面三个伪类的行为就都能推出来。

### 2.1 编译期做了两件事

以 Vite（`@vitejs/plugin-vue`）为例，一个 SFC 编译时会发生两件事：

1. **模板**：给当前组件模板里的每个元素添加 `data-v-xxxxxxx` 属性（`xxxxxxx` 是编译时为该组件生成的唯一 hash）
2. **样式**：给 style 块里每个选择器的**最后一个目标选择器**追加 `[data-v-xxxxxxx]` 属性选择器

```vue
<!-- 编译前 -->
<template>
  <div class="example">hi</div>
</template>

<style scoped>
.example {
  color: red;
}
</style>
```

编译后（hash 为编译生成的示意值，每个组件不同）：

```html
<div class="example" data-v-f3f3eg9>hi</div>
```

```css
.example[data-v-f3f3eg9] {
  color: red;
}
```

属性选择器靠「元素上有没有这个属性」匹配，天然把样式限制在了「本组件模板渲染出来的元素」上。

### 2.2 关键规则：属性只加在「最后一个目标」上

后代选择器的改写规则是最值得记住的一点：

```css
/* 编译前 */
.a .b { color: red; }

/* 编译后：属性选择器追加在最后一个选择器 .b 上，而不是 .a 上 */
.a .b[data-v-f3f3eg9] { color: red; }
```

这意味着 scoped 样式要命中，**链条上最后一个目标元素必须是本组件自己的元素**（带 `data-v-xxx`）。子组件内部的元素没有这个属性，所以选不中——这就是「样式出不去」的根源，也是后面三个伪类改写逻辑的出发点。

> 💡 **提示：** 属性选择器参与 CSS 特异性计算，等级等同一个 class。所以 `.a .b` 被 scoped 后特异性从 `(0,1,1)` 变成 `(0,2,1)`，写覆盖样式时心里要有数；用 `:deep()` 覆盖第三方样式时通常恰好够用，若对方自己也写了嵌套选择器，可能还需再提高特异性。

> ⚠️ **注意：** 官方文档提醒，scoped 下裸写元素选择器（如 `p { color: red }`）与属性选择器组合后，浏览器匹配开销会慢很多倍；换成 class 或 id 选择器（如 `.example { ... }`）则几乎可以消除这部分损失。所以 scoped 样式里尽量写 class，不要裸写元素选择器。

### 2.3 两个重要特例

**子组件的根节点会同时带父组件的 `data-v` 属性**。这是官方有意的设计，目的是让父组件能为子组件根元素设置布局样式（尺寸、间距、定位）：

```vue
<!-- Parent.vue -->
<template>
  <Child class="box" />
</template>

<style scoped>
/* ✅ 有效：子组件根元素会同时带上父组件的 data-v-parent */
.box {
  margin: 20px;
}
</style>
```

**插槽内容带的是父组件的 `data-v` 属性**。插槽内容由父组件编译渲染，元素上打的是父组件的 `data-v-parent`，而不是子组件自己的属性。所以子组件的 scoped 样式默认选不中插槽内容——这正是 `:slotted()` 要解决的问题（见 3.2 节）。

### 2.4 哪些元素有 data-v 属性

`data-v` 属性是编译期写进渲染函数、随元素创建时打上的。因此：

| 元素 | 是否带 data-v | 说明 |
| :--- | :--- | :--- |
| 模板中渲染的元素 | ✅ | 组件模板里写的标签 |
| 子组件根元素 | ✅ | 带子组件和父组件两个属性 |
| 插槽内容 | ✅ | 但带的是父组件的属性 |
| `<teleport>` 传送的元素 | ✅ | Vue 照常渲染，只是换了 DOM 位置 |
| `v-html` 注入的内容 | ❌ | 只是设置 `innerHTML`，不经过模板编译 |
| 第三方库动态创建的 DOM | ❌ | 运行时 `appendChild` 插入的节点 |

后两类元素选不中 scoped 样式，需要用 `:deep()` 或 `:global()`（见第三章、第五章）。

## 三、三种伪类详解

### 3.1 :deep() —— 穿透子组件内部

`:deep(X)` 是**深度选择器**：让属性选择器提前注入到 `:deep()` 之前的本组件选择器上，`X` 部分原样保留、不追加属性，于是能命中任何后代元素——包括子组件内部的元素。

```vue
<template>
  <div class="wrapper">
    <Child />
  </div>
</template>

<style scoped>
/* 命中 .wrapper 下所有 .inner，无论它在哪个子组件里 */
.wrapper :deep(.inner) {
  color: red;
}
/* 编译为：.wrapper[data-v-f3f3eg9] .inner */
</style>
```

`:deep()` 前面也可以没有任何祖先选择器，表示命中组件内所有匹配后代：

```css
/* 编译为：[data-v-f3f3eg9] .inner */
:deep(.inner) {
  color: red;
}
```

配合 SCSS 嵌套写法（最常见的形式）：

```vue
<style lang="scss" scoped>
.wrapper {
  padding: 10px;

  // scss 嵌套展开后即 .wrapper :deep(.inner)
  :deep(.inner) {
    color: red;
  }
}
</style>
```

典型场景有两个：**覆盖子组件 / 第三方组件库的内部样式**；**给 `v-html` 注入的内容设置样式**——`.article p` 编译后是 `.article p[data-v-f3f3eg9]`，而注入的 `p` 没有属性选不中；换成 `.article :deep(p)` 编译为 `.article[data-v-f3f3eg9] p` 即可命中。

> ⚠️ **注意：** `:deep()` 打破了组件样式隔离。子组件内部类名一变（升级、重构），穿透规则就悄悄失效，所以能通过 props / class 暴露样式钩子的子组件，优先用钩子而不是 `:deep()`。

### 3.2 :slotted() —— 作用于插槽内容

`:slotted(X)` 让子组件的 scoped 样式可以命中**插槽传入的内容**。回忆 2.3 节：插槽内容带的是父组件的 `data-v` 属性，子组件样式选不中它们；`:slotted()` 编译后会改用带 `-s` 后缀的标记属性来匹配插槽内容，运行时插槽内容会被打上这个标记。

```vue
<!-- Child.vue：提供插槽的子组件 -->
<template>
  <div class="card">
    <slot />
  </div>
</template>

<style scoped>
/* 给插槽传进来的 .item 设置默认颜色 */
:slotted(.item) {
  color: red;
}
/* 编译为：.item[data-v-f3f3eg9-s] */
</style>
```

```vue
<!-- Parent.vue：使用方 -->
<template>
  <Child>
    <!-- 这个 p 带父组件的 data-v 属性，只有 :slotted() 能让子组件命中它 -->
    <p class="item">插槽内容</p>
  </Child>
</template>
```

典型场景：封装卡片、列表等容器组件时，给插槽内容的文字、图标设置一套**默认外观**。

> ⚠️ **注意：** `:slotted()` 只在**提供插槽的子组件**里写才有意义。在使用方（父组件）里不需要它——插槽内容本来就带父组件的 `data-v` 属性，父组件的 scoped 样式直接就能选中。

### 3.3 :global() —— 全局规则

`:global(X)` 让这条规则**完全不追加 `data-v` 属性**，编译后就是普通全局 CSS：

```vue
<style scoped>
:global(body) {
  background: #f5f5f5;
}
/* 编译为：body { background: #f5f5f5 } */
</style>
```

```css
/* ⚠️ :global() 之前的祖先选择器会被直接丢弃 */
.wrapper :global(.overlay) {
  z-index: 999;
}
/* 编译为：.overlay { z-index: 999 } —— .wrapper 并没有出现在结果里 */
```

适用对象：`body`、`html` 这类组件模板之外的元素；第三方库运行时动态创建、不带 `data-v` 属性的 DOM。

> ⚠️ **注意：** `:global()` 里的 class 会和页面上其他同名 class 互相覆盖。尽量用它包 `body`、`html`、唯一的命名空间 class，不要包 `p`、`li` 这类宽泛选择器，否则等于把 scoped 退化成了全局 CSS。

### 3.4 局部与全局混合：多个 style 块

一个 SFC 可以同时写多个 style 块，各自决定是否 scoped。全局的部分（如页面级 reset）放在不带 scoped 的块里，比全部塞进 `:global()` 更清晰：

```vue
<style>
/* 全局：原样输出 */
body {
  margin: 0;
}
</style>

<style scoped>
/* 局部：只作用于本组件 */
.box {
  color: red;
}
</style>
```

## 四、与相关写法对比

### 4.1 Vue 2 的深度选择器旧写法

Vue 2 时代深度选择器有三种写法，各有适用场景；Vue 3 统一为函数式的 `:deep()`，旧写法被标记为弃用——编译器目前仍能识别它们（编译结果与 `:deep()` 一致），但会输出弃用警告，随时可能移除：

| 写法 | Vue 2 适用场景 | Vue 3 状态 |
| :--- | :--- | :--- |
| `>>>` | 纯 CSS（scss/less 中会报语法错） | 仍能编译，输出弃用警告 |
| `/deep/` | scss / less | 仍能编译，输出弃用警告 |
| `::v-deep` | 任意 | 仍能编译，输出弃用警告（组合器写法额外警告） |
| `:deep()` | —— | ✅ 唯一推荐写法 |

同样的关系也适用于另外两个伪类：`::v-slotted`、`::v-global` 是 `:slotted()`、`:global()` 的兼容别名，编译结果完全相同，推荐统一用冒号开头的函数式写法。

> 💡 **提示：** 迁移方法很机械——把 `::v-deep .inner`、`>>> .inner`、`/deep/ .inner` 统一改成 `:deep(.inner)`，注意 `:deep()` 把目标选择器**包进括号**，而不是接在后面。

### 4.2 scoped 与 CSS Modules

Vue SFC 还有另一种样式隔离方案 `<style module>`（CSS Modules）。两者对比：

| 维度 | `<style scoped>` | `<style module>` |
| :--- | :--- | :--- |
| 隔离机制 | 元素加 `data-v` 属性 + 属性选择器 | class 名编译成 hash（如 `.red_1a2b3`） |
| 模板使用方式 | class 照常书写，零成本 | 需通过 `$style.red` 绑定 |
| 穿透手段 | `:deep()` / `:slotted()` / `:global()` | `:global(…)` / `composes` |
| 典型场景 | 常规业务组件 | 需要导出、复用 class 的库组件 |

一句话选择建议：日常业务组件用 `<style scoped>` 就够了；CSS Modules 的价值在 class 组合与导出，多数团队用不到。

## 五、实际应用场景

### 5.1 覆盖第三方组件内部样式

第三方组件库的内部结构无法改源码，只能从外部穿透：

```vue
<template>
  <div class="search">
    <SearchInput placeholder="搜索" />
  </div>
</template>

<style lang="scss" scoped>
.search {
  // 穿透组件库内部，改输入框的圆角
  :deep(.input-inner) {
    border-radius: 999px;
  }
}
</style>
```

先用浏览器 DevTools 找到内部元素的 class，再用 `:deep()` 包住它写覆盖规则。

### 5.2 v-html 渲染的富文本

接口返回的 HTML 片段用 `v-html` 渲染，内容不经过模板编译、没有 `data-v` 属性：

```vue
<template>
  <div class="article" v-html="content"></div>
</template>

<style lang="scss" scoped>
.article {
  line-height: 1.8;

  // ❌ .article p 编译为 .article p[data-v-x]，注入的 p 没有属性，选不中
  // ✅ 用 :deep() 让属性落在 .article 上
  :deep(p) {
    margin: 0 0 12px;
  }
  :deep(img) {
    max-width: 100%;
  }
}
</style>
```

### 5.3 给插槽内容设置默认外观

容器类组件用 `:slotted()` 给插槽内容定一套默认样式，使用方不写样式也能正常看：

```vue
<!-- TagList.vue -->
<template>
  <div class="tag-list">
    <slot />
  </div>
</template>

<style scoped>
.tag-list {
  display: flex;
  gap: 8px;
}

:slotted(span) {
  padding: 2px 8px;
  border-radius: 4px;
  background: #eee;
  font-size: 12px;
}
</style>
```

### 5.4 全局样式与局部样式共存

组件里既要写全局规则（如覆盖 `body` 背景），又要写局部规则：

```vue
<style scoped>
:global(body) {
  background: #f7f8fa;
}

.local-header {
  height: 48px;
}
</style>
```

> 💡 **提示：** 如果全局规则很多，单独用一个不带 scoped 的 `<style>` 块（见 3.4 节）比一堆 `:global()` 更易读。

### 5.5 第三方库动态创建的 DOM

轮播图、拖拽库等运行时 `appendChild` 插入的节点没有 `data-v` 属性。节点**在组件 DOM 树内部**的用 `:deep()`，**被移到 `body` 下**（组件树之外）的用 `:global()`：

```vue
<style lang="scss" scoped>
/* 动态节点仍挂在 .carousel 内部：用 :deep() */
.carousel :deep(.slide) {
  border-radius: 8px;
}
</style>

<style>
/* 动态节点被挂到 body 下（如全屏弹层）：组件树之外，只能全局匹配 */
.custom-overlay {
  z-index: 999;
}
</style>
```

## 六、常见问题与注意事项

**scoped 只防「泄漏」，不防「入侵」。** 自己的样式出不去，但外部的全局样式（第三方库 CSS、别人的 `:global()`）照样能影响本组件元素。样式隔离是单向的，出现「莫名被覆盖」时先查全局样式来源。

**`v-html`、第三方动态 DOM 没有 `data-v` 属性**，scoped 样式选不中：在组件树内的用 `:deep()`，在 `body` 下的用 `:global()`（原理见 2.4 节）。

**`:deep()` 是逃生舱，不是常规武器。** 它把子组件内部结构耦合进了父组件样式，子组件一重构就失效；能通过 props、class 钩子解决的，优先用钩子。

**`:global()` 滥用会让 scoped 失去意义。** 它编译后就是裸的全局 CSS，同名 class 互相覆盖，建议只包 `body`、`html` 或带命名空间前缀的 class。

**子组件根节点会被父组件 scoped 命中**（设计使然，见 2.3 节）。反过来写父组件样式时要意识到：你给子组件根元素设置的规则，可能与子组件自己根节点上的规则叠加层叠。

**递归组件小心后代选择器。** 官方文档专门提醒：`.a .b` 这类选择器，如果匹配到 `.a` 的元素内部包含递归子组件，递归内部**所有层**的 `.b` 都会被命中——因为递归组件的每一层都是本组件、都带同一个 `data-v` 属性，链尾约束形同虚设。需要控制作用范围时，给递归层加上按深度区分的 class。

**`@keyframes` 动画名会被 scoped 重命名。** 编译时动画名会追加组件标识（如 `color` 变成 `color-test`），`animation` 属性里的引用同步改名，所以两个组件写同名动画不会互相覆盖，不需要手动加前缀。

## 七、总结

- scoped 的本质：编译期给模板元素加 `data-v-hash` 属性、给选择器末尾追加同名属性选择器
- 后代选择器的属性只加在**最后一个目标**上，所以样式只能命中本组件自己的元素
- 子组件根节点同时带父组件属性（父组件可为它设布局样式）；插槽内容带父组件属性（子组件选不中）
- `:deep()`：穿透子组件内部与 `v-html` 内容，编译为 `祖先[data-v-x] 后代`
- `:slotted()`：让子组件样式命中插槽内容，编译为 `目标[data-v-x-s]`
- `:global()`：整条规则脱离 scoped，编译为普通全局 CSS
- Vue 2 的 `>>>`、`/deep/`、`::v-deep` 统一迁移为 `:deep()`
- scoped 只防泄漏不防入侵；`:deep()`、`:global()` 是逃生舱，能不用就不用
