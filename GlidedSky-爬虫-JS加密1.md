### 题目链接
http://www.glidedsky.com/level/crawler-javascript-obfuscation-1

#### 思路
首先，抓包看一下数据在哪个请求，通过观察，显然请求 URL 中 `t` 和 `sign` 参数是加密参数  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209195249.png)  


接下来，跟一下调用栈，打下断点  
在这里我给大家在图片中用红框提前标上了在哪出现的参数加密  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209195908.png)  


一般情况下，分析的可以直接点击 `send` 那个地方，在跳转的地方打上断点，点击美化后断点情况如下图  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209200249.png)  

点击下一页，触发断点，如图示，很简单就发现了加密参数的生成代码  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209200430.png)  

![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209200731.png)  
接下来就是就是复现了，很简单， Python 都能简单就复现了，这里就不介绍了。  


#### 有趣的知识点
如果你在跟调用栈的时候，跟到最上层，你会发现这是个 jsfuck 混淆，如下所示  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209201043.png)  

怎么还原呢？  

其实也很简单，将混淆的代码复制出来，找到代码最后一个括号（一般在最末尾）  
把括号里的内容复制出来，在目标网站的浏览器控制台执行即可  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209201502.png)  
看，是不是就是刚才断点到的那段 JS 呢？  

前面不是还有一点代码么？到这里其实弄不弄都行了，还想折腾上面那段没还原的也很简单  
刚才那段代码前第 2 个括号的内容（这个要含括号，括号不成对）复制出来，依然是到浏览器控制台执行  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/005/20210209202311.png)  
是不是这样就对这种类型的混淆有了更深刻的理解呢？

最后，本文代码传送门 [click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_005.py)