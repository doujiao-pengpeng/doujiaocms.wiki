## Promise Methods
大部分的promise的方法在Q库中的q对象都有实现，这个对象既可以接受一个promise也可以不接受，在之后的例子中，我们先创建一个完成状态的promise对象。例如 `when(5, onFulfilled)` 和`Q(5).then(onFulfilled)`是等价的，所有和promise对应的方法都起了一样的名字

一些方法是以js的保留字命名的，如`try` `catch` `finally`等。这些清晰地表明了同步结构和异步操作的并行性，他们像火车的轨道一样。然而只有在ES5以上才能作为属性名使用，在老版本的浏览器是不行的，如果你没有使用coffeescript之类的语法糖，那就像这样使用他们q['try'],而不是q.try

##Core Promise Methods
#### promise.then(onFulfilled, onRejected, onProgress)
这个then方法来自promise/A规范，而且多了一个progress处理函数
#### promise.catch(onRejected)
`promise.then(undefined, onRejected)`的语法糖，在不支持ES5的浏览器，使用`.fail()`
#### promise.progress(onProgress)
不推荐使用：因为这个方法可能在版本2中被其它方法代替，支持的并不是很好。
语法糖，等价于`promise.then(undefined, undefined, onProgress)`，`onProgress`时间处理程序接受一个传递给当前promise的参数值，这个参数值是从defferd的`nortify`方法或者上一个promise传递过来的、
#### promise.finally(callback)
`promise.fin`非ES5浏览器
像最后的条款，它允许你查看成功或者失败状态的值，但是你这样做的话，将不能对返回值做任何修改，仅仅是查，这对搜集资源很有帮助，比如关闭数据库链接，删除对象的某个键值，
#### promise.done(onFulfilled, onRejected, onProgress)
非常像then()，在处理拒绝状态下不同。如果这里没有拒绝处理，不管是promise没有被拒绝还是压根没有提供拒绝处理函数，

这个方法应该被用来终止promise链

## Promise-for-Object Methods
#### promise.get(propertyName)
返回一个promise对象回去对象的属性名，等于
```
promise.then(function (o) {
    return o[propertyName];
});
```
#### promise.post(methodName, args)