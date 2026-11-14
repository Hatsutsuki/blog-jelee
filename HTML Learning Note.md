## 19.超链接_跳转锚点

什么是锚点？—— 网页中的一个标记点。 

具体使用方式： 

* ### 第一步：设置锚点

  ```html
  <!-- 第一种方式：a标签配合name属性 -->
  <a name="test1"></a>
  
  <!-- 第二种方式：其他标签配合id属性 -->
  <h2 id="test2">我是一个位置</h2>
  ```

  >注意点：
  >
  >1. 具有<span style="color: orange;">herf</span> 属性的 <span style="color: orange;">a</span> 标签是超链接，具有 <span style="color: orange;">name</span> 属性的<span style="color: orange;">a</span>标签是**锚点**。
  >2. <span style="color: orange;">name</span> 和 <span style="color: orange;">id</span> 都是区分大小写的，且 id 最好别是数字开头。

* ### 第二步：跳转锚点

  ```html
  <!-- 跳转到test1锚点-->
  <a href="#test1">去test1锚点</a>
  
  <!-- 跳到本页面顶部 -->
  <a href="#">回到顶部</a>
  
  <!-- 跳转到其他页面锚点 -->
  <a href="demo.html#test1">去demo.html页面的test1锚点</a>
  
  <!-- 刷新本页面 -->
  <a href="">刷新本页面</a>
  
  <!-- 执行一段js,如果还不知道执行什么，可以留空，javascript:; -->
  <a href="javascript:alert(1);">点我弹窗</a>
  
  ```

## 20.超链接_唤起指定应用

| 标签名 | 标签语义 | 常用属性                                                     | 单/双 标签 |
| :----: | -------- | ------------------------------------------------------------ | ---------- |
|   a    | 超链接   | <b><span style="color: orange;">href</span></b>：指定要跳转到的具体目标。<br><b><span style="color:orange">target</span></b>：控制跳转时如何打开页面，常用值如下：<p style="text-align:center; color:green">_self ：在本窗口打开。<br>_blank ：在新窗口打开。</p><br><b><span style="color: orange;">id</span></b>：元素的唯一 标识，可用于设置锚点。<br><b><span style="color: orange;">name</span></b>:元素的名字，写在<b><span style="color: orange;">a</span></b>标签中，也能设置锚点。 | 双         |

* ### 唤醒指定应用

通过<b><font color="orange">a</font></b>标签，可以唤起设备应用程序。

```html
<!-- 唤起设备拨号 -->
<a href="tel:10010">电话联系</a>

<!-- 唤起设备发送邮件 -->
<a href="mailto:10010@qq.com">邮件联系</a>

<!-- 唤起设备发送短信 -->
<a href="sms:10086">短信联系</a>

```
## 21.列表

### 1. 有序列表

   概念：有顺序或侧重顺序的列表。

   ```html
   <h2>要把大象放冰箱总共分几步</h2>
   <ol>
   	<li>把冰箱门打开</li>
   	<li>把大象放进去</li>
   	<li>把冰箱门关上</li>
   </ol>
   ```

### 2. 无序列表

   概念：无顺序或不侧重顺序的列表。

   ```html
   <h2>我想去的几个城市</h2>
   <ul>
       <li>成都</li>
       <li>上海</li>
       <li>西安</li>
       <li>武汉</li>
   </ul>
   ```

### 3. 列表嵌套

   概念：列表中的某项内容，又包含一个列表（注意：嵌套时，请务必把解构写完整）。

   ```html
   <h2>我想去的几个城市</h2>
   <ul>
       <li>成都</li>
       <li>
           <span>上海</span>
           <ul>
               <li>外滩</li>
               <li>杜莎夫人蜡像馆</li>
                   <li>
                   <a href="https://www.opg.cn/">东方明珠</a>
                   </li>
               <li>迪士尼乐园</li>
       	</ul>
       </li>
       <li>西安</li>
       <li>武汉</li>
   </ul>
   ```

   > 注意：<b><font color="orange"> li </font></b>标签最好写在<b><font color="orange"> ul </font></b>或 <b><font color="orange">ol</font></b>中，不要单独使用。

### 4. 自定义列表

   1. 概念：所谓自定义列表，就是一个包含<b><font color="red">术语名称</font></b>以及<b><font color="red">术语描述</font></b>的列表。
   2. 一个<b><font color="orange">dl</font></b>就是一个自定义列表，一个<b><font color="orange">dt</font></b>就是一个术语名称，一个<b><font color="orange">dd</font></b>就是术语描述（可以有多 个）。

   ```html
   <h2>如何高效的学习？</h2>
   <dl>
       <dt>做好笔记</dt>
       <dd>笔记是我们以后复习的一个抓手</dd>
       <dd>笔记可以是电子版，也可以是纸质版</dd>
       <dt>多加练习</dt>
       <dd>只有敲出来的代码，才是自己的</dd>
       <dt>别怕出错</dt>
       <dd>错很正常，改正后并记住，就是经验</dd>
   </dl>
   ```

   ## 22.表格
### 1. 基本结构
   1. 一个完整的表格由：**表格标题**、**表格头部**、**表格主体**、**表格脚注**，四部分组成。

   1. 表格涉及到的标签：

      **`table`**：表格

      **`caption`**：表格标题

      **`thead`**：表格头部

      **`tbody`**：表格主题

      **`tfoot`**：表格注脚

      **`tr`**：每一行

      **`th`**、**`td`**：每一个单元格（备注：表格头部中用**`th`**，表格主体、表格脚注中用： **`td`** ）

   1. 具体编码

      ```html
      <table border="1">
          <!-- 表格标题 -->
          <caption>学生信息</caption>
          <!-- 表格头部 -->
          <thead>
              <tr>
                  <th>姓名</th>
                  <th>性别</th>
                  <th>年龄</th>
                  <th>民族</th>
                  <th>政治面貌</th>
      		</tr>
      	</thead>
      	<!-- 表格主体 -->
      	<tbody>
      		<tr>
                  <td>张三</td>
                  <td>男</td>
                  <td>18</td>
                  <td>汉族</td>
                  <td>团员</td>
      		</tr>
      		<tr>
                  <td>李四</td>
                  <td>女</td>
                  <td>20</td>
                  <td>满族</td>
                  <td>群众</td>
              </tr>
              <tr>
                  <td>王五</td>
                  <td>男</td>
                  <td>20</td>
                  <td>回族</td>
                  <td>党员</td>
              </tr>
              <tr>
                  <td>赵六</td>
                  <td>女</td>
                  <td>21</td>
                  <td>壮族</td>
                  <td>团员</td>
              </tr>
      	</tbody>
      	<!-- 表格脚注 -->
      	<tfoot>
      		<tr>
                  <td></td>
                  <td></td>
                  <td></td>
                  <td></td>
                  <td>共计：4人</td>
              </tr>
      	</tfoot>
      </table>
      ```
### 2. 常用属性

|     | 标签名     | 标签语义  | 常用属性                                                                                                                                                                                                            | 单/双标签 |
| --- | ------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
|     | `table` | 表格    | `width`:设置表格宽度。<br>`height`:设置表格最小高度，表格最终高度可能比设置 的值大。<br>`border`:设置表格边框宽度。<br>`cellspacing`:设置单元格之间的间距。                                                                                                        | 双     |
|     | `thead` | 表格头部  | `height`:设置表格头部高度。<br>`align`:设置单元格的水平对齐方式，可选值如下:<br>			1. `left`:左对齐<br>			2. `center`:中间对齐<br>			3. `right`:右对齐<br>`valign`:设置单元格垂直对齐方式，可选值如下:<br>			1.`top`:顶部对齐<br>			2.`middle`:中间对齐<br>			3.`bottom`:底部对齐 | 双     |
|     | `tbody` | 表格主体  | 常用属性与`thead`相同                                                                                                                                                                                                  | 双     |
|     | `tr`    | 行     | 常用属性与`thead`相同                                                                                                                                                                                                  | 双     |
|     | `tfoot` | 表格脚注  | 常用属性与`thead`相同                                                                                                                                                                                                  | 双     |
|     | `td`    | 普通单元格 | `width`:设置单元格的宽度，同列所有单元格全都受影响。<br>`height`:设置单元格的高度，同行所有单元格全都受影响。<br>`align`:设置单元格的水平对齐方式。<br>`valign:设置单元格的水平对齐方式。`<br>`rowspan`:指定要跨的行数。<br>`colspan`:指定要跨的列数。                                                | 双     |
|     | `th`    | 表头单元格 | 常用属性与`td`相同。                                                                                                                                                                                                    | 双     |

   注意点:

   > 1.  `<table>`元素的`border`属性可以控制表格边框，但`border`值的大小，并不控制单元格边框的宽度， 只能控制表格最外侧边框的宽度，这个问题如何解决？—— 后期靠 **CSS** 控制。
   > 2.  默认情况下，每列的宽度，得看这一列单元格最长的那个文字。
   > 3. 给某个`th`或 `td`设置了宽度之后，他们所在的那一列的宽度就确定了。
   > 4. 给某个`th`或`td`设置了高度之后，他们所在的那一行的高度就确定了。

### 3. 跨行跨列

   1. `rowspan`:指定要跨的行数。*竖向合并单元格*
   1. `colspan`:指定要跨的列数。*横向合并单元格*

## 23.常用标签补充

| **标签名** | **标签含义**                               | 单/**双标签** |
| ---------- | ------------------------------------------ | ------------- |
| **`br`**   | 换行                                       | 单            |
| **`hr`**   | 分隔                                       | 单            |
| **`pre`**  | 按原文显示（一般用于在页面中嵌入大段代码） | 双            |

> 注意点：
>
> 1. 不要用**`br`**来增加文本之间的行间隔，应使用**`<p>`**元素，或后面即将学到的**<font color=red>CSS</font>** 的**`margin`**属性。
> 1. **`<hr>`**的语义是分隔，如果不想要语义，只是想画一条水平线，那么应当使用**<font color=red>CSS</font>**完成。

## 24.表单

概念：一个包含交互的区域，用于收集用户提供的数据。

### 基本结构

简单梳理：

| 标签名       | 标签语义 | 常用属性                                                     | 单/双标签 |
| ------------ | -------- | ------------------------------------------------------------ | --------- |
| **`form`**   | 表单     | **`action`**：用于指定表单的提交地址（需要与后端人员沟通后确定）。<br>**`target`**：用于控制表单提交后，如何打开页面，常用值如下：<br><center>**`_self`**：在本窗口打开。</center><br><center>**`_blank`**：在新窗口打开。<br>**`method`**：用于控制表单的提交方式，暂时只需了解，在后面 $\color{#F00}{Ajax}$的课程中，会详细讲解。 | 双        |
| **`input`**  | 输入框   | **`type`**：设置输入框的类型，目前用到的值 **`text`**，是表示普通文本。<br> **`name`**：用于指定提交数据的名字，（需要与后端人员沟通后确定）。 | 单        |
| **`button`** | 按钮     | 本小节暂不涉及                                               | 双        |

> 在本小节，我们先记住表单的整体形式，稍后会对表单控件进行详细讲解。

示例代码

```html
<form action="https://www.baidu.com/s" target="_blank" method="get">
    <input type="text" name="wd">
    <button>去百度搜索</button>
</form>
```

## 25.常用表单控件

1. 文本输入框

   ```html
   <input type="text">
   ```

   > 常用属性如下：
   >
   > **`name`**属性：数据的名称。
   >
   > **`value`**属性：输入框的默认输入值。
   >
   > **`maxlength`**属性：输入框最大可输入长度。

2. 密码输入框

   ```html
   <input type="password">
   ```

   > 常用属性如下：
   >
   > **`name`**属性：数据的名称。
   >
   > **`value`**属性：输入框的默认输入值（一般不用，无意义）。
   >
   > **`maxlength`**属性：输入框最大可输入长度。
   
3. 单选框

   ```html
   <input type="radio" name="sex" value="female">女
   <input type="radio" name="sex value="male">男
   ```

   > 常用属性如下：
   >
   > **`name`**属性：数据的名称。注意：想要当选效果，多个**`radio`**的**`name`**属性值要保持一致。
   >
   > **`value`**属性：提交的数据值。
   >
   > **`checked`**属性：让该单选按钮默认选中。

4. 复选框

   ```html
   <input type="checkbox" name="hobby" value="smoke">抽烟
   <input type="checkbox" name="hobby" value="drink">喝酒
   <input type="checkbox" name="hobby" value="perm">烫头
   ```

   > 常用属性如下：
   >
   > **`name`**属性：数据的名称。
   >
   > **`value`**属性：提交的数据值。
   >
   > **`checked`**属性：让该单选按钮默认选中。
