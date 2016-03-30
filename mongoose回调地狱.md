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
这样也就明白了，如果需要获取多个查询结果，就要嵌套多个，不仅难看，而且有多个错误处理函数重复，这就是**目前我所理解的回调地狱**，百度了下，发现了一些解决方案，看了几个，普遍的就是**promise**解决方案，以前在群里面就听说了promise，好像还有generator，不过现在先研究promise。