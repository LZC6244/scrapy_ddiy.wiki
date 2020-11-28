### 题目链接 
http://match.yuanrenxue.com/match/2

### 解题思路
1. 抓包发现有两次额外的请求，且发现 cookie 关键字段为 `m`   

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128153226.png)

2. 对于第一个请求的响应， Chrome 无法加载出来，这里选择使用 fiddler 发包查看  
   换成火狐浏览器或者其他抓包工具亦可，不同抓包工具不同时间得到的响应会略有不同（目测只是变量名不同），不影响解混淆  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128153833.png)  
    
    显然这段 js 就是生成 cookie 的代码。接下来，我们把它复制出来，删除标签，格式化美化一下，这里就不贴出来了。

    **开头定义一个数组，然后对这个大数组里的内容进行位移，再定义一个解密函数，后面频繁调用该解密函数。**
    
    **很明显的 ob混淆 的特征**

    此时，可以用一下猿人学官方解ob混淆工具 `http://tool.yuanrenxue.com/decode_obfuscator` ，如下图  

    ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128162951.png) 

3. 将解混淆后的代码复制到本地环境，格式化， cookie 中的 m 字段在哪生成的显而易见  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128163311.png) 

4. 稍微改动一下 `_0x15f454` 函数，将 m 直接打印出来，看能不能行  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128163936.png)   

5. 运行后发现程序一直没有输出，也不结束，那就一个个函数跟着走看看吧。  

   `_0x7fd22d` 就是个生成时间戳的函数，没有问题  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128165243.png) 

   `_0x2cc8d5` 函数中 `_0x44c1dd` 是个函数，且声明了就马上执行了，没有参数也无法传参，没有对全局变量进行修改，虽然有返回值但是没有赋值给其他变量   
   所以，这段代码应该是没用的，先暂时把它注释掉，`_0x51b1c4` 同理。`_0x2cc8d5` 函数注释部分如下图  
   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128165949.png) 

6. 改完之后，运行后效果如下  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128170220.png)

   那么，我们定位到这一行看看， `navigator` 是个浏览器对象，本地环境没有是正常的，貌似可以直接去浏览器执行下 `navigator["vendorSub"]` 看看是啥结果就行  
  但是，这前面的代码有句 `eval(_0x242fa2(qz))` ，会不会里边对其进行了修改？稳当点，下断点看看

7. debug 后，我们先看看 `_0x242fa2(qz)` 执行后是个啥

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128171444.png)

   看来是多虑了。。。  

   但是也好，很明显这段代码是段没用的，并且是在搞事情，搞了我们 console.log 等，所以这里我们把它注释掉，重新执行下代码  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128174057.png)

   哦豁，m 这不就出来了么！等下，m 后面跟个 undefined 是啥意思？我们重新看下 qz 后面的代码流程。  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128174356.png)

   这里有个小坑， global 在浏览器环境中是不存在的，因为本地用的是 nodejs 执行，所以这个判断分支通过了，不然应该走的是 `try catch` 流程

8. `try catch` 流程的话，前面的代码并没有对 `navigator["vendorSub"]` 进行修改，那么我们直接去浏览器执行下看看它到底是个啥就行

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128175036.png)

   原来就是个空字符串啊。。。

   那么，`try catch` 这段就可以改为  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128175219.png)

   我们再重新执行下代码，结果如下，m 完美出来了呀 φ(゜▽゜*)♪  

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128175454.png)

9. ok ，那么接下来我们拿代码生成的 m 去发包看看能不能成功

   ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/002/20201128175905.png)

   完美！成功拿到数据！！这题到这里基本就解决了，下面的可看可不看   
 
   m 和上图不一致是因为上面的我还没有用就过期了，很明显 m 是个和时间戳相关的值嘛。。。 

10.美化 js 。  
  上面注释掉的可以都删掉了。  

  然后 qz 这个变量是个隐式全局变量，我们可以把它拿出来放到代码最上方显示声明。  
  
  最后验证下生成的 m 参数有没有问题就行了

最后，本文 复现 [js 代码传送门](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/scripts/js/yuanrenxue/002.js) 和 [python 解题代码传送门](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/yuanrenxue/yuanrenxue_002.py)