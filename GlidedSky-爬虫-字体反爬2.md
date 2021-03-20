### 题目链接
http://www.glidedsky.com/level/crawler-font-puzzle-2


#### 思路
思路接 [GlidedSky 爬虫 字体反爬1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%AD%97%E4%BD%93%E5%8F%8D%E7%88%AC1)   

首先，我们还是审查元素  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/009/20210320094831.png)  

多翻几次页，发现和**字体反爬1**不同的是，对于同一个阿拉伯数字比如 3 ，每次访问会是不同的字形来映射  
比如 ③、Ⅲ 等（字体反爬1是固定比如 5 映射 3）  

 
对此，我们需要具体了解下字形映射具体路径  
**分析前置：** 将 base64 字体转换为 ttf 字体文件（便于使用字体编辑器查看），再将 ttf 转换为 xml 文件（分析字体映射规则）  
具体操作请看[GlidedSky 爬虫 字体反爬1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%AD%97%E4%BD%93%E5%8F%8D%E7%88%AC1)    
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/009/20210320100953.png)  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/009/20210320100451.png)  
映射路径是 **xml** `cmap 中 code 得到 name => 通过 name 得到 GlyphOrder 的 id （真实数字减一）`   
（例子图只是恰好 cmap 中的 code = name ，用这个例子也是为了指明有这种特殊情况防止分析的时候被干扰）

**剩下的就不用多说了**  


最后，本文代码 [click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_009.py)