`Clipboard` 是我们主要的构造函数，下面是其暴露的 API 与用法。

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
