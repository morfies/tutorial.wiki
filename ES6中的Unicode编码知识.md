在`es6`之前，`js`中的字符串编码仅仅是基于`16-bit`的，即所有字符串相关的属性或者方法，都是基于"每`16-bit`表示一个字符"的规范。

`UCS-2`和`UTF-16`两种编码都是基于`16-bit`的，其中历史上前者是`js`最初的选择，因为前者先于后者诞生。  
曾经，世界上的所有字符都可以用`16-bit`全部搞定的，但是今非昔比，`Unicode`的出现就是为了解决世界上所有的字符都能够以一种统一的方式来编码。这些全球唯一的标识符被称之为**码点**(`code point`)，码点从0开始，*一种编码负责将码点映射到对应的字符单元上*。  

`Unicode`主要讲码点分为两个区间，前面的`2^16`个码点被称为基本面，所有超过这个范围的码点被称为补充面，补充面里面的码点已经不能用`16-bit`标示完整了，`UTF-16`的解决方案就是将其拓展到两个`16-bit`单元，也就是说任何一个字符，它可能是`16-bit`，也可能是`32-bit`。  

`es5`中所有的字符串操作都是基于`16-bit`的，那么在遇到超过这个范围的字符时，就会遇到意料之外的结果，比如：   

     var text = "🐔";  
     console.log(text.length);                      // 2  
     console.log(/^.$/.test(text));                 // false  
     console.log(text.charAt(0));                   // ""  
     console.log(text.charAt(1));                   // ""  
     console.log(text.charCodeAt(0));               // 55357  
     console.log(text.charCodeAt(1));               // 56340  

在这个例子中，单个`Unicode`字符被`UTF-16`使用了**代理对**的方式编码了，即`js`的字符操作将其当做了两个`16-bit`的字符串，于是`length`是2，用正则去匹配仅一个字符返回`false`，`charAt`不能正确识别读取到的`16-bit`的字符串，`charCodeAt`返回每个`16-bit`对应的码点，这是`es5`所能做到的最好的了。  

那么，`es6`既然已经实现了支持`Unicode`，我们就来具体看看`es6`中的`Unicode`是怎么玩的。  

### codePiontAt方法
es6完全支持Unicode的第一个例子就是codePointAt，该方法能够用来获取给定的string中某个位置的Unicode码点，注意是Unicode码点，在方法接受一个编码单元的位置(16-bit为一单元)，而不是字符位置(因为字符可能是Unicode字符，那么它占有两个编码单元)，返回值是一个整形，标示的是对应位置的Unicode的码点值：  

    var text = "🐔a";
    console.log(text.charCodeAt(0));               // 55357
    console.log(text.charCodeAt(1));               // 56340
    console.log(text.charCodeAt(2));               // 97 

    console.log(text.codePointAt(0));               // 128020
    console.log(text.codePointAt(1));               // 56340
    console.log(text.codePointAt(2));               // 97   

可以看到，`codePointAt`方法和`charCodeAt`方法类似，只是出了基本面之外的字符会有差异。
在text中第一个字符为非基本面中的字符，所以它是需要两个`16-bit`(两个编码单元)t来表示的，即该字符串`length`为3，可以看到`codePointAt`能够正确读取一个字符的完全编码，而`charCodeAt`则只能夸一个编码单元(`16-bit`)读取，后面两个位置两者的输出是一样的，因为这两个位置上的字符都只占据一个编码单元。  

下面的方法可以简单方便的判断一个指定的字符是否被两个编码位编码：  

    function is32Bit(c){
        return c.codePointAt(0) > 0xFFFF;
    }
    console.log(is32Bit("🐔"));  //true
    console.log(is32Bit("a"));    //false

### String.fromCodePoint()
当ECMAScript提供一种方式做某事时，也总会提供一种方式完成相反的事。你能使用`codePointAt`获取某个字符的码点，那么你也可以用`String.fromCodePoint`将一个码点转换为单一的字符：  

    `String.fromCodePoint(128020);    //"🐔"`    
  
你可以将`fromCodePoint`当做是`fromCharCode`的完整版本，两者在处理基本面中的字符集时，产生的结果是一致的。  

### 转义非基本面中的字符
`es5`允许字符串包含`16-bit`的转码后的`Unicode`字符，被转义后的字符串形式上是'\u'后面接上该字符的码点的16进制的4位数字。例如：  

`console.log('\u0061');                   //"a"`  

但是如果你尝试着去转义一个大于FFFF的码点，即非基本面中的字符，es5是处理不正确的：  

`console.log('\u1f414');           //"ὁ4" `  

由于es5规定转义后的十六进制只能包含4位数字，`\u1f414`被当做了两个字符，`\u1f41`和`4`，于是打印出来的就是那样了。
es6解决了这个问题，只要将非基本面中的字符的16进制编码用大括号圈起来就能正确处理了：  

console.log('\u{1f414}');         //"🐔"  

请确保这招的使用范围仅限于支持es6的环境，其它环境会是语法错误，不过有个简单的方式可以检查是否支持：  

    function supportsExtendedEscape(){
        try{
            eval("'\\u{00FF1}'");
            return true;
        }catch(ex){
            return false;
        }
    }  

### 正则表达式中的u标志
常用的很多字符串操作的完成都是基于正则的，而正如一开始展示的那样，正则也是及时`16-bit`为一个编码单元来工作的，这就是为什么在文章开头的例子中单字符匹配的正则失败了。  
为了解决这个问题，`es6`定义了一个新的正则标志，即**u**，意味着**Unicode**。  
当一个正则带上了u标志，它就切换到以字符而非编码单元为基础的工作模式，这就意味着即使字符串中包含非基本面中的字符(两个编码单元标示)，正则也能正确处理了：  

    var text = "🐔";
    console.log(text.length);                 //2
    console.log(/^.$/.test('🐔'));            //false
    console.log(/^.$/u.test('🐔'));           //true  

增加u标志可以让正则正确的按字符为单位去匹配字符串。  

es6原生并没有支持一种方式可以决定一个字符串有多少码点组成，借助u标志，我们可以轻松实现该功能：  

    function codePointLength(text){
        var result = text.match(/[\s\S]/gu);
        return result?result.length:0;
    }
    console.log(codePointLength("abc"));         //3
    console.log(codePointLength("🐔bc"));        //3   


参考资料：
本文主要参考 **Understanding ECMAScript 6** 一书的内容