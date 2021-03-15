### 题目链接
http://www.glidedsky.com/level/crawler-font-puzzle-1


#### 思路
审查元素发现网页上显示的数字和源码中的数字不一致  

![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315200955.png)  

**font-family** 指明了字体名称  

此时我们可以搜索一下 **font-family*** 或者 **font-face** （[点我了解font-face](https://developer.mozilla.org/zh-CN/docs/Web/CSS/@font-face)）

![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315201102.png)  

`data:font;charset=utf-8;base64,`  后那段字符串就是字体文件经 base64 编码后的内容  
 
至于字体文件格式，`format("truetype")` 告诉我们它是 **ttf** 格式

为了方便查看字体文件内容，我们可以使用如下代码将字体文件保存到本地  

```python
import base64

font_face='xxxx'
with open('test.ttf','wb') as f:
    f.write(base64.b64decode(font_face))
```

字体文件可以网上自行查找字体编辑器查看，这里我使用的是 [FontForge](https://fontforge.org/en-US/)  

**至于解题思路的话，看下图就行了（5->2,7->6,2->8...）**  
**就是搞映射嘛**

![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315203853.png)   

**如果映射关系是死的，那么我们可以写死，接下来就不管一撸到底**  
**但是显然本题映射关系是动态的**  


动态映射的话，我们先看下 ttf 文件的内容好了，看下每次是哪里变化   
ttf 无法查看其内部内容，在这里我们选择将其转换为 xml 文件查看  
**下面是 ttf 转 xml 的代码**  

```python
from fontTools.ttLib import TTFont

font = TTFont('test.ttf')
font.saveXML('test.xml')
```

`<GlyphOrder>` 标签，可以看到 id 和 name  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315210038.png)   

`<cmap>` 标签，可以看到编码和 name 的对应关系，可以看出（重点）  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315210105.png)   

`<glyf>` 标签，可以看到用于描述字体形状的坐标点（此处不关注，字体形状无变化）  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/008/20210315210149.png)   

看到这，这道题怎么做相信已经是一目了然了  

在这里要提一嘴的是，为了方便，不必每次都创建一个 ttf 文件  
我们可以使用 Python 标准库 `from io import BytesIO`   

最后，本文代码传送门 [click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_008.py)