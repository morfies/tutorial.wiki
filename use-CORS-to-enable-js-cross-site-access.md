最近，为了提高系统并发，项目切换到cdn serve静态资源的方式，原来所有服务端渲染的jade模板全部换成html，直接走cdn，静态页面再通过js ajax方式访问我们自己服务器拿动态数据，走客户端渲染模式。
 
以前的方式就是`jsonp`， 但在已经开发趋于稳定的项目而言，切换为`jsonp`显然是不能接受的  
>* `jsonp`是需要你修改业务代码以支持前端`callback`的，虽然几行代码都能搞定，但每个服务端接口都得改，或者，你这些服务端接口有其他地方以非`jsonp`的方式调用，那么还不能允许你直接修改这些接口
>* 而如果你添加新接口，显然，这更是不好的，你的代码会充满重复逻辑
 
[那么cors来拯救你](http://stackoverflow.com/questions/10636611/how-does-access-control-allow-origin-header-work)

>同源的定义： **协议+域名+端口号**，这三者决定两个`url`是否同源。  

当用js `ajax`从网站A访问网站B的内容时，浏览器默认行为认为这是跨域的不安全访问而限制住，那么，可以在网站B返回内容的server接口中，添加返回头`'Access-Control-Allow-Origin'`，如果`value`设为*，则表明任何其他网站都可以以跨域的方式访问该接口，如果你需要限定特定的源访问，那么，`value`里面列出你的源就好了。
 
不过有个关键点需要理解，就是浏览器的同源限制策略是如何工作的呢？
>网站A请求网站B的资源，浏览器总是会在网络层面上请求该资源，并且会在这里发生对同源策略的检查工作，如果网站A不被B允许，浏览器会在这里触发XMLHttpRequest error错误，并且拦截住该请求的内容。
 
简单解释是这样的，详细的解释请看参考[资料](http://stackoverflow.com/questions/10636611/how-does-access-control-allow-origin-header-work)

CORS机制默认是不会将跨域请求的cookies包含到最终到达服务器接口的请求中的，因为这会很容易引入CSRF攻击危害，这与JSONP不同，JSONP始终都会将cookies包含进去。
如果是普通页面，上面一个返回头设置好了就够了，那么如果你的跨域请求接口涉及到用户数据时(比如通过cookie鉴权)，那么，你还需要其它  
`'Access-Control-Allow-Credentials'`返回头的作用：  
为了降低`CSRF`的风险，`CORS`机制要求`server`和`client`协商在请求中包含`cookie`是被允许的，于是服务器就通过`'Access-Control-Allow-Credentials'`返回头告知`client`，其`cookie`是被允许的；同时，`client`是需要在其`XMLHttpRequest`中将`withCredentials`字段设置为`true`，比如`jquery`的`ajax`设置方式是：  
```js
$.ajax({
   url: a_cross_domain_url,
   xhrFields: {
      withCredentials: true
   }
});
```

`'Access-Control-Expose-Headers'` 返回头是另一个需要考虑的字段，该字段的作用是：
`CORS`机制需要`server`明确给予`client`访问其返回头的权限，通过`server`端设置该字段，`client`端就能在跨域访问的请求中，访问服务端返回的请求头了。

