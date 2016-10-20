clipboard 指的是 Clipboard 的实例，下面是其暴露的 API 与用法。

## clipboard 对象的属性
以下属性均为库初始化，不要直接用 `.` 操作符去改写！
```javascript
Object.keys(clipboard);
// ["subscribers", "trigger", "target", "action", "type"]
```
* `trigger`：即接受点击事件的元素
* `target`：被复制/剪切内容的提供元素
* `action`：`copy` 或 `cut`
* `type`：1 或 2（复制内容的提供者是输入框等可编辑元素还是一般不可编辑元素）
* `subscribers`：用于实现订阅-发布机制的属性

## Clipboard.prototype.on()/Clipboard.prototype.subscribe()
我们在这里使用了事件订阅-发布模式，所以我们可以为 clipboard 对象注册事件及其执行函数。

### 订阅事件：success, error
第一个参数为字符串 `success` 或 `error`（暂时还只支持这两个），分别对应点击后复制/剪切操作 **成功** 或 **失败** 的状态。
```javascript
clipboard.on('success', fn);
```

### 执行函数
用于注册事件订阅的执行函数接受两个参数，在对应注册事件触发时，会为每个执行函数传入两个参数，一个是当前的 `clipboard` 对象，一个是事件字符串。

并且 clipboard.js 支持一次性为一个事件注册多个执行函数。
```
let fn1 = function (clipboard, statu) {
    console.log('statu');
};

let fn2 = function (clipboard, statu) {
    console.error(clipboard.action);
};

clipboard.on('error', [fn1, fn2]);
```

## Clipboard.prototype.cancel()/Clipboard.prototype.unsubscribe()
与 `on()` 和 `unsubcribe()` 相对应，用于取消事件订阅。可接受一个执行函数数组，批量取消。
```javascript
clipboard.cancel('error', [fn1, fn2]);
```

## Clipboard.prototype.destroy()
注销一个 clipboard 对象。注销后，对应的点击-复制/剪切功能被取消！
```javascript
clipboard.destroy();
```