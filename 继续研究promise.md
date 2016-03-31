##参考文档
[JavaScript异步编程的Promise模式](http://www.infoq.com/cn/news/2011/09/js-promise)

今天又看了一篇关于promise的文章，再次理解promise.
对于恶心的回调地狱带来的问题，再简单陈诉一下，嵌套的回调会使代码难以理解，我们需要仔细分析哪些代码用于业务逻辑，哪些代码处理异步函数调用，代码结构支离破碎，错误处理也被分解了，需要在各个错误的地方做错误处理。

promise代表了一种可能会长时间运行而且不一定完整的操作结果。这种模式不会阻塞和等待长时间的操作完成，而是返回一个承诺（promise）的结果。通常promise还有一个then方法，用来注册状态变化的回调函数。
```
searchTwitter(term).then(filterResults).then(displayResults);
```
而这承诺在任何时刻有三种状态，未完成（unfulfilled)，成功(resovled)，失败(rejected)。在commonjs的promise/A中，then方法会返回另一个promise对象，便于形成promise管道和异步操作链。如```then(resolvedHandler, rejectedHandler) ``` ,这样就能在状态转变时，调用相应的处理函数了。

下面跟着网上大神的教程，手动搭建一个promise的框架，最后使用一种网上已经编写好的库，用于我们的promise应用

创建promise对象
```
var Promise = function(){
    //初始化promise
}
```
接下来，定义then方法，接受两个参数（注意一定要是函数作为参数）用于处理完成和拒接状态
```
Promise.prototype.then(onResolved,onRejected){
    //状态转换时调用处理函数
}
```
同时还需要两个方法执行从未完成到完成或拒绝状态的转换
```
Promise.prototype.resolve = function(value){
    //从未完成到完成的转变
}
Promise.prototype.reject = function(){
    //从未完成到拒绝的转变
}
```
下面是大大的单个ajax的实例
```
function searchTwitter(term) {

    var url, xhr, results, promise;
    url = 'http://search.twitter.com/search.json?rpp=100&q=' + term;
    promise = new Promise();
    xhr = new XMLHttpRequest();
    xhr.open('GET', url, true);

    xhr.onload = function (e) {
        if (this.status === 200) {
            results = JSON.parse(this.responseText);
            promise.resolve(results);
        }
    };

    xhr.onerror = function (e) {
        promise.reject(e);
    };

    xhr.send();
    return promise;
}

function loadTweets() {
    var container = document.getElementById('container');
    searchTwitter('#IE10').then(function (data) {
        data.results.forEach(function (tweet) {
            var el = document.createElement('li');
            el.innerText = tweet.text;
            container.appendChild(el);
        });
    }, handleError);
}
```
处理单个貌似还把我们的事情给搞复杂了。而promise主要是解决回调嵌套的，下面看具体怎样实现
此时我们需要另外一个when方法，来存储promise对象列表。用于等待所有的promise操作处理完成
```
Promise.prototype.when = fucntion(){
    //处理promises
}
```
例子
```
var container, promise1, promise2;
container = document.getElementById('container');
promise1 = searchTwitter('#IE10');
promise2 = searchTwitter('#IE9');
Promise.when(promise1, promise2).then(function (data1, data2) {

    /* Reshuffle due to date */
    var totalResults = concatResults(data1.results, data2.results);
    totalResults.forEach(function (tweet) {
        var el = document.createElement('li');
        el.innerText = tweet.text;
        container.appendChild(el);
    });
}, handleError);
```
以上代码的大致意思是将promises 作为arguments传递给when方法，之后会在then方法中将各个promises的状态转换的返回值作为参数传递给then的完成处理函数，用于处理。

>在实际的Promise库，when方法有很多变种，比如.all() .some() .any() 详细说明可以参考其中一个实现，when.js。除了common.js 其它如jQuery，Dojo都有自己的promise实现，利用的是Deffer,具体实现方法差不多，

总结：以上都是偶然间看到一个教程，算是自己将它的教程敲了大半，便于自己理解，这是原文链接[JavaScript异步编程的Promise模式](http://www.infoq.com/cn/news/2011/09/js-promise)写的真不错。

其实说了这么多，我自己也没有实际操练过，大致懂了promise的原理了，下面挑一个网上的库，开始解决自己的问题了。
好吧，初生牛犊不怕虎，凭自己的感觉选择了q.js。下面就是它的学习了、
