---
tags: [Note]
created: 2026-10-03 15:02:10
---

# **Dev-Notes**

## Css

### Grid 与 Flex

1. **Flex（弹性布局）**
      - **维度**：一维布局（只管行 或 只管理列）。

      - **比喻**：像排队，一条路走到黑。

      - **场景**：导航栏、按钮组、垂直居中、左右分栏。

      - **Tailwind写法**：`flex justify-between items-center`
       
      - **原生CSS写法**：
        
        ```css
        .container {
          display: flex;
          justify-content: space-between;
          align-items: center;
        }
        ```

2. **Grid（网格布局）**

      - **维度**：二维布局（同时控制行 和 列）。

      - **比喻**：像货架，可以规定每层放几个商品。

      - **场景**：照片墙、卡片列表、整体页面骨架。

      - **Tailwind写法**：`grid grid-cols-3 gap-4`

      - **原生CSS写法**：

        ```css
        .container {
          display: grid;
          grid-template-columns: repeat(3, 1fr);
          gap: 1rem;
        }
        ```
      
3. 两者都必须有一个**父容器**作为“货架”，里面的**子元素**才是“商品”。

#### Grid 核心用法

1. **父容器**：声明为网格模式

   - 原生 CSS：`display: grid;`
   - Tailwind：`grid`

2. **列划分**：设置几列，并平分宽度

   - 原生 CSS：`grid-template-columns: repeat(3, 1fr);`
   - Tailwind：`grid-cols-3`
   - `fr` 是 Grid 特有的单位，代表剩余空间的比例（fraction）。`1fr 1fr 1fr` 就是三等分。

3. **子元素**：自动被塞进格子里。

4. **独有功能**

   - 可以让某个子元素横跨多列

   - **原生CSS写法**：`grid-colum: span 3;`

   - **Tailwind**：`col-span-3`

   - 常配合动态绑定使用，如

     ```html
     <div :class="item.isBig ? 'col-span' - 'col-span-1'">
     ```

## JavaScript

### 本地存储

1. **localStorage**

   - **作用**：可以将数据永久存储在本地，除非手动删除


   - **特性**：
     - 可以多窗口(页面)共享(同一浏览器可以共享)
     - 以键值对的形式存储使用
     
   - **语法**：

     - 存储数据，(如果有相应的键，那就是修改数据)

       ```javascript
       localStorage.setItem(key,value)
       ```

     - 获取数据

       ```javascript
       localStorage.getItem(key)
       ```

     - 删除数据

       ```js
       localStorage.removeItem(key)
       ```


   - 本地存储只能存储字符串数据类型


2. **sessionStorage**
   - **特性**
     - 生命周期为关闭浏览器窗口
     - 用法跟localStorage基本相同


3. **存储复杂数据类型**

   - 需要将复杂数据类型转换成JSON字符串，在存储到本地
   - 语法：**JSON.stringify**(复杂数据类型)

   ```javascript
   const goods = {
       name:'飘香麻辣锅'
       price:3.5
   }
   localStorage.setItem('goods',JSON.stringify(goods))
   ```
   
   - 把取出来的字符串转换为对象
   - 语法：**JSON.parse**(JSON字符串)

   ```javascript
   const obj = JSON.parse(localStorage.getItem('goods'))
   console.log(obj)
   ```

###  操作元素属性

#### 操作元素样式属性

1. 通过style属性操作CSS
   - 语法:`对象.style.样式属性 = 值`
   - 属性有连接符，需要转换为`小驼峰`命名法
   - 赋值时，需要添加css单位
   - 示例`document.body.style.overflow = '';`

### 事件监听

1. 让程序检测是否有事件发生，一旦有事件触发，就立即调用一个函数做出响应，也称为注册事件

2. 语法：`元素对象.addEventListener('事件类型',要执行的函数)`

3. 事件监听三要素

   - **事件源**:元素对象就是事件源，哪个dom元素被触发了，要获取dom元素
   - **事件类型**:指触发方式，例如鼠标点击，屏幕滚动`'scroll'`
   - **事件调用的函数**:要做什么事

4. 函数是触发之后执行，每触发一次就执行一次

5. 移除事件监听

   - 语法：`元素对象.removeEventListener('事件类型',要移除的函数)`

   - **必须传入与添加时相同的函数引用**，匿名函数无法移除

   - 通常在组件销毁、页面卸载或不再需要监听时移除，防止内存泄漏

   - 示例:

     ```javascript
     window.removeEventListener('scroll', onScroll);
     ```

6. 常用事件源:`window`

   - `window` 是浏览器提供的全局对象，代表整个浏览器窗口
   - 页面滚动、窗口大小变化等全局事件，都需要在`window`上监听
   - 常用属性:`window.scrollY`
     - 获取页面在垂直方向已滚动的像素距离
     - 初始为`0`，往下滚动数值增大

7. addEventListener 的第三个参数{passive: true}（可选）

   - 默认情况下，浏览器会等待事件处理函数执行完，确认没有调用 `preventDefault()` 阻止默认行为后，才执行页面滚动
     
   - 如果事件处理函数**不需要阻止滚动**（比如只是检测滚动距离），可以传入 `{ passive: true }` 来告诉浏览器直接滚动，此时如果调用 `event.preventDefault()` 尝试阻止滚动，该调用会被忽略，且控制台会报警告。
     
   - 效果：提升滚动流畅度，尤其在移动端效果明显
     
   - 示例：
     
        ```javascript
        window.addEventListener('scroll', onScroll, { passive: true });
        ```

### Window对象

#### Window:scroll() 方法

1. 语法(两种调用方式)

   - 方式一:`window.scroll(x,y)`传入x,y坐标(像素)
   - 方式二:`window.scroll(options)`传入配置对象

2. 方式二中的options要包含以下属性对象

   - `top`:指定沿 Y 轴滚动窗口或元素的像素数。
   - `left`:指定沿 X 轴滚动窗口或元素的像素数。
   - `behavior`确定滚动是即时完成还是以平滑动画进行。该选项是一个字符串，必须取以下值之一：
     - `smooth`:滚动应该平滑地进行动画展示
     - `instant`:滚动应在一次跳转中即时完成
     - `auto`:滚动行为由 [`scroll-behavior`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Reference/Properties/scroll-behavior) 的计算值来决定

3. 使用options示例：

   ```javascript
   window.scroll({
     top: 100,
     left: 100,
     behavior: "smooth",
   });
   ```

4. `window.scroll()` 与 `window.scrollTo()` 完全相同，是别名。

## Vue3

### 生命周期

1. **概念**:`Vue`组件实例在创建时要经历一系列的初始化步骤，在此过程中`Vue`会在合适的时机，调用特定的函数，从而让开发者有机会在特定阶段运行自己的代码，这些特定的函数统称为：生命周期钩子。
2. `Vue3`生命周期
   - 创建阶段：`setup`
   - 挂载阶段：`onBeforeMount`、`onMounted`
   - 更新阶段：`onBeforeUpdate`、`onUpdated`
   - 卸载阶段：`onBeforeUnmount`、`onUnmounted`
3. 详情
   - `onMounted(() => {...})`组件挂载到页面后执行其中代码
   - `onUnmounted(() => {...})`**组件卸载前执行其中代码**，必须在这里清理`onMounted`中添加的全局监听、定时器等，防止内存泄漏

### v-for

1. **基本语法**

    `v-for="(item, index) in items" :key="index"`

2. **参数解读**
   - **item**：变量名，可更改，表示当前遍历到的数组元素。
   - **index**：是一个变量名，可更改。表示当前数组中的位置，和 `for` 中的 `i` 相当，从 `0` 开始，每次循环 `+1`。在 Vue 模板中，`index` 的值作为只读变量不可以直接修改。
     - 如果不需要知道当前元素位置，只需要值，可以不写 `index`。
   - items：需要要遍历的**数组/数据源**
   - **v-for 作用**：用于循环列表数据，即数组、对象等。

3. 语法

   - 需要写在需要重复生成的html元素上
   - 使用{{ 变量名.属性名 }}渲染数据

#### key

1. **作用**
   - 是 Vue 用来识别每个元素的“身份证号”。
   
2. **取值推荐**

   - 一般选中数据中的唯一 ID，或者列表项本身（仅限基本类型且唯一）。
   - **注意**：如果列表会动态变化且有交互，**不要使用 `index` 即数组的索引号**。使用 `index` 可能导致状态错乱（如输入框内容错位）。

#### v-bind

1. **作用**

   - 让 HTML 属性变成动态的，可以随 Vue 数据变化而变化。
   - 是数据与属性的连接线，数据变，属性自动变。

2. **语法与简写**

   - 完整写法：`v-bind:属性名="表达式"`
   - 简写：`：属性名="表达式"`（省略 `v-bind`，仅保留冒号）

#### 二者的结合

- `key` 的值是动态变化的，所以需要绑定 `v-bind`。
- 这也是为什么我们通常写成 `:key="item.id"` 而不是 `key="item.id"`，前者是动态绑定，后者只会被当成普通字符串。


**完整代码示例：**

```vue
<div v-for="(item, index) in items" :key="item.id">
  {{ index }} - {{ item.name }}
</div>
```
