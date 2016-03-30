## 引言
基于mvc的设计思想，对路由处理做了重构，新建了Dbopt.js即数据库操作对象，设置静态方法，增，删，改，单查，多查，分页查，等等。而不是将数据处理也放到route里面，降低了耦合度。但是问题来了，而问题的根源就是用于高并发的回调函数，至此我才理解了，经常看到的回调地狱到底是什么！
## 情景
现在我要获取一个集合的文档数量，同时也要获取集合的前10个文档，即分页实现。代码如下
```
//获取前10个文档
var query=obj.find({}).sort({'date':-1}).skip(0).limit(10);
query.exec(function(err,doc){
    callback(err,doc,pageInfo);
});

//获取当前集合文档数量
obj.find({}).count().exec(function(err,doc){
    callback(err,doc);
})
```
接下来就发现问题了，就是`find()`的结果是异步呈现的，也就是说我再外部定义一个变量，在回调函数内部是获取不到查询值的，因为回调函数是异步的，在还没有传递结果之前，我们定义的变量已经被使用（处理过了），即返回值是undefined。看下面代码
```
var a;
obj.find(funciton(err,doc){
    a=doc;
})

console.log(a);//undefined
```
而且我们也不能像这样返回，

```
var a=obj.find(funciton(err,doc){
    return doc;
});

console.log(a);//promise对象
```
**你发现恶心了吧！！！！**
所以我们如果想要同时获取数量和结果文档的话，需要嵌套回调函数，即
```
obj.find(function(err,doc){
    obj.count(function(err,nums,doc){
        处理数据吧
    });
});
```
这样也就明白了，如果需要获取多个查询结果，就要嵌套多个，不仅难看，而且有多个错误处理函数重复，这就是**目前我所理解的回调地狱**，百度了下，发现了一些解决方案，比如利用async，或者eventProxy，普遍的就是**promise**解决方案，以前在群里面就听说了promise，好像还有generator，不过现在先研究promise。
## 什么是promise
>Node.js提供的非阻塞IO模型允许我们利用回调函数的方式处理IO操作，但是当需要连续的IO操作时，你的回调函数会多重嵌套，代码很不美观，而且不易维护，而且可能会有许多错误处理的重复代码，也就是所谓的“Pyramid of Doom”。

>利用CommonJs的Promise来封装异步函数，使用统一的链式API来摆脱多重回调的噩梦

CommonJs的Promise规范有许多种，我们一般讨论的是Promise/A+规范，它定义了Promise的基本行为。

promise是一个对象，通常代表一个未来异步操作。这个操作可能成功也可能失败，它有三种状态 ```Pending，Fulfilled，Rejected```,反别代表未完成、已完成、失败。一旦Promise对象的状态从Pending变成Fulfilled或者Rejected任意一个，它的状态都没有办法再被改变。

核心方法，then(),这个方法去操作未来可能成功后返回的值或者是失败的原因。这个then方法是这样子的：
```
promise.then(onFulfilled, onRejected)
//该方法接收两个参数，通常是两个函数，一个用来处理成功后的结果，一个用来处理失败后的原因
**如果传递给它的不是一个函数，这个参数将会被忽略**
//同时该方法返回的还是promise对象，这个给了我们实现像jquery链式调用的可能。
```
下面我们来研究下这两个参数，首先浮现在我脑海中的是成功函数应该接受一个参数doc表示成功结果，失败函数接受一个err表示错误原因，用于错误处理。

>两个函数能返回值，如果返回的是promise对象，整体then方法返回的就是一个promise对象，如果不是promise对象，该值是下一个then方法的成功函数的第一个参数，但是如果没有对应的成功失败函数，则返回的是上一个promise的返回值。
如果有异常抛出，还是会返回promise对象，只不过在下一个then方法中会将Error传递给失败函数的第一个参数。

好吧看的我是云里雾里的。觉得还是代码来的实在。
但是这个promise仅仅是个规范，下面就是规范的实现q库，之前也听说过，现在终于要揭开它神秘的面纱了。
## 规范的实现，q 库
>q是一个对Promise/A+有着较好实现规范的库。
首先我们需要创建一个Promise对象，关于Promise对象创建的规范在Promise/B中，这里不做详细的解释，直接上代码
这是人家的，对于B,好吧，我还是小白

```
 function(flag){
        var defer = q.defer();
        fs.readFile("a.txt", function(err, data){
        if(err) defer.reject(err);
            else defer.resolve(data);
            });
            return defer.promise;
    }
```

多数Promise的实现在Promise的创建上大同小异，通过创建一个具有promise属性的defer对象，如果成功获取到值则调用defer.resolve(value)，如果失败，则调用defer.reject(reason)，最后返回defer的promise属性即可。这个过程可以理解为调用defer.resolve将Promise的状态变成Fulfilled，调用defer.reject将Promise的状态变成Rejected。

在面对一系列连续的异步方法时，怎么利用Promise写出漂亮的代码呢？看下下面的例子

```
promise0.then(function(result){
        // dosomething
        return result;
    }).then(function(result) {
        // dosomething
        return promise1;    
    }).then(function(result) {
        // dosomething
    }).catch(function(ex) {
        console.log(ex);
    }).finally(function(){
        console.log("final");
    });
```

在上面的代码中，then方法只接受OnFulfilled，而catch方法实际上就是then(null, OnRejected)，这样的话只要一系列异步方法只要始终是成功返回值的，那么代码就会瀑布式的向下运行，如果其中任意一个异步方法失败或者发生异常，那么根据CommonJs的Promise规范，将执行catch中的function。q还提供了finally方法，从字面上也很好理解，就是不论resolve还是reject，最终都会执行finally中的function

看上去似乎不错，代码更以维护且美观了，那么如果希望并发呢？
```
  q.all([promise0, promise1, promise2]).spread(function(val0, val1, val2){
       console.log(arguments);
  ).then(function(){
       console.log("done");
  }).catch(function(err){
       console.log(err);
  });
```
也为并发提供了api，调用all方法并传递一个Promise数组即可继续使用then的链式风格。还有像q.nfbind等可以将Node.js的原生API转化成Promise来统一代码格式也是挺好的。更多api在这里就不一一详述了

好吧，这个是网上的教程，看完了，大致对promise有了清楚的认识，promise主要是处理nodejs控制流的问题。确实es6也实现了原生的promise，明天再好好研究，并应用到程序中。