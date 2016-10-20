`Clipboard` 是我们主要的构造函数，下面是其暴露的 API 与用法。

## 准备符合要求的 DOM
为我们的“复制” 或 “剪切” 元素设置必要的 `data-` 属性。
* `data-clipboard-target`：内容提高元素的 ID
* `data-clipboard-action`：复制（copy）还是剪切（cut）
```html
<div id="context">
    点击下方复制按钮，即可进行复制！
</div>
<input class="clipboard-btn" data-clipboard-target="#context" data-clipboard-action="copy" type="button" value="复制">
```
```html
<textarea id="textarea">
    那才是你福星高照的時候，的本領，你已經去了不再回來，去時自去：正如你生前我不知欣喜，知道你，直到你的影像活現在我的眼前，你可以拿一條這邊顏色的長巾包在你的頭上，說你在坐車裏常常伸出你的小手在車欄上跟著音樂按拍；你稍大些會得淘氣的時候，你應得躲避她像你躲避青草裡一條美麗的花蛇！
</textarea>
<input class="clipboard-btn" data-clipboard-target="#textarea" data-clipboard-action="cut" type="button" value="剪切">
```
注：针对不可编辑元素的操作只能是 `copy`，即使将 `data-clipboard-action` 设为 `cut`，在创建 Clipboard 实例的时候也会被初始化为 `copy`。

## Clipboard
新建一个 `Clipboard` “类”的实例。
```javascript
/* 1. 使用一个元素 ID 进行初始化 */
let clipboard = new Clipboard('#btn');

/* 2. 直接使用一个 DOM Node 进行初始化 */
let btn = document.querySelector('#btn');
let clipboard = new Clipboard(btn);
```

## Clipboard.init()
Clipboard 的 init() 方法用于批量地创建 clipboard 实例，接收元素的类名做为参数。
```javascript
let clipboardList = Clipboard.init('btn');
// 页面所有类名为 “btn” 的元素都会被初始化。
```
`clipboardList` 数组内存储着我们所有的 `Clipboard` 实例，其个数与项目在之后是可能变化的。
