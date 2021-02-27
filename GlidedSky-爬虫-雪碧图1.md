### 题目链接
http://www.glidedsky.com/level/web/crawler-sprite-image-1

#### 思路
首先，对数字进行审查元素，如下所示  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/006/20210227110149.png)  
网页中的数字并非文本，而是通过 `css` 中的 `background-position-x` 渲染的图片，典型的雪碧图  


**css 雪碧图即 css sprite，也被称为 css 精灵，是一种 css 图像合成技术**  
**一般是将网站上用到的一些图片整合到一张图片中，然后利用 css 的背景定位来显示需要显示的图像部分**


对于本题，鼠标悬浮于此处也可看到雪碧图所用图片  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/006/20210227112708.png)  


抓包发现，当前页面的数字的 div 的 class 如下  
![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/006/20210227113852.png)  
这里可得到所有数字的 div 的 class 值


本题是通过 `background-position-x` 来实现雪碧图的[（点我了解）](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-position-x)  
在进行多次翻页和观察页面元素后，发现 background-position-x 的值的绝对值按照 0-9 这样递增  
观察发现，同一页中 background-position-x 的值对应的数字是一样的（如 -11px 对应 数字1）  
那么，是不是意味着把所有的 background-position-x 的值取出来去重排序后即可将 px 映射到数字？  
但是有个问题，假如本页面数字组成无需 0-9 全数字呢？比如缺失数字 7 ？  



在经过观察后，相邻数字之间的 px 最大相差也就是 15 ，且雪碧图本身的高度也就是 15px （这是不是个提示？）  
我们不妨大胆预设下 15 就是相邻数字的最大差值  
那么，对于上面的缺失数字问题，我们可以为差值超过 15 的 background-position-x 进行填充，形成占位效果


写的可能有些混乱，但是其实懂雪碧图的原理和 `css` 如何通过 `background-position-x` 来实现雪碧图  
就不用看上边扯淡，自己弄更有成就感



最后，本文代码传送门 [click herer](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_006.py)