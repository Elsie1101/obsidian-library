
`<span>`标签是Web开发中十分常见的小范围样式和行为控制工具，非常适合需要对文本中的特定部分进行微调的情况。
`<p>这是一个<span class="highlight">重要</span>的内容。</p>`
```css
.highlight {
    color: red;
    font-weight: bold;
}
```

基本都是由键值对组成：

css中常用的属性（控制页面布局，样式，动画等）：
### 1. **颜色和背景**

- **`color`**：设置文本颜色，例如：`color: red;`
- **`background-color`**：设置背景颜色，例如：`background-color: #f0f0f0;`
- **`background-image`**：设置背景图片，例如：`background-image: url('image.jpg');`
- **`background-size`**：设置背景图片的大小，例如：`background-size: cover;`

### 2. **字体和文本**

- **`font-family`**：设置字体系列，例如：`font-family: Arial, sans-serif;`
- **`font-size`**：设置字体大小，例如：`font-size: 16px;`
- **`font-weight`**：设置字体粗细，例如：`font-weight: bold;`
- **`line-height`**：设置行高，例如：`line-height: 1.5;`
- **`text-align`**：设置文本对齐方式，例如：`text-align: center;`
- **`text-decoration`**：设置文本装饰（如下划线），例如：`text-decoration: underline;`
- **`text-transform`**：设置文本大小写转换，例如：`text-transform: uppercase;`

### 3. **布局**

- **`width`** 和 **`height`**：设置宽度和高度，例如：`width: 100px; height: 200px;`
- **`margin`**：设置外边距，例如：`margin: 10px;`
- **`padding`**：设置内边距，例如：`padding: 20px;`
- **`border`**：设置边框，例如：`border: 1px solid black;`
- **`display`**：设置元素的显示方式，例如：`display: block;`、`display: inline;`、`display: flex;`
- **`position`**：设置元素的定位方式，例如：`position: absolute;`、`position: relative;`
- **`top`**、**`right`**、**`bottom`**、**`left`**：设置定位偏移量，需配合`position`使用。
- **`z-index`**：设置堆叠顺序，通常用于绝对定位元素，例如：`z-index: 10;`

### 4. **盒模型**

- **`box-sizing`**：设置盒模型的计算方式，例如：`box-sizing: border-box;`
- **`border-radius`**：设置圆角，例如：`border-radius: 10px;`

### 5. **动画和过渡**

- **`transition`**：设置过渡效果，例如：`transition: all 0.3s ease;`
- **`transform`**：进行2D或3D转换，例如：`transform: rotate(45deg);`
- **`animation`**：设置动画，例如：`animation: myAnimation 2s infinite;`

### 6. **Flexbox（弹性布局）**

- **`display: flex`**：启用Flex布局。
- **`flex-direction`**：设置主轴方向，例如：`flex-direction: row;`
- **`justify-content`**：设置主轴对齐方式，例如：`justify-content: center;`
- **`align-items`**：设置交叉轴对齐方式，例如：`align-items: flex-start;`

### 7. **Grid（网格布局）**

- **`display: grid`**：启用Grid布局。
- **`grid-template-columns`** 和 **`grid-template-rows`**：定义列和行，例如：`grid-template-columns: 1fr 1fr;`
- **`gap`**：设置网格单元间距，例如：`gap: 10px;`

### 8. **响应式**

- **`@media`**：媒体查询，用于设置响应式样式，例如：
    
```css
@media (max-width: 600px) {     
	body {         
		background-color: lightblue;
	} 
}
```
    

这些CSS属性可以单独或组合使用，为网页元素添加丰富的样式和行为，使页面更具美感和交互性。


-----
### 1. **CSS选择器的优先级**

- **优先级规则**：选择器的优先级决定了当多个选择器应用于同一元素时，哪个样式会生效。优先级规则通常是：
    - 内联样式（`style`属性） > `id`选择器（例如：`#header`） > 类选择器（例如：`.container`） > 元素选择器（例如：`p`）。
- **优先级越高的选择器会覆盖优先级低的选择器**。因此，通常先定义低优先级的基础样式，然后覆盖高优先级的特殊样式。
### 2. **样式定义的覆盖顺序（从上到下）**

- 如果**同一个选择器**在样式表中多次出现，后定义的样式会覆盖前面的样式。（执行最新的属性）
### 3. **样式属性的书写顺序（建议）**

- **虽然属性的顺序不会影响CSS的最终效果**，但通常有一些规范和习惯，以便代码更易于维护和阅读。可以按以下逻辑顺序编写属性：
    - 布局相关（如`display`、`position`、`flex`等）
    - 盒模型相关（如`width`、`height`、`margin`、`padding`等）
    - 边框和背景（如`border`、`background`等）
    - 字体和文本样式（如`font-size`、`color`、`text-align`等）
    - 其他样式和动画（如`transition`、`transform`等）
