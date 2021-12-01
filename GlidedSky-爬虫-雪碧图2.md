### 题目链接
http://www.glidedsky.com/level/crawler-sprite-image-2

#### 思路
雪碧图的处理思路大致如 [雪碧图1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E9%9B%AA%E7%A2%A7%E5%9B%BE1) 所描述  

本题是通过 `background-position-x` 和 `background-position-y` 实现雪碧图的  

在进行多次翻页和观察页面元素后，并未发现其有什么规律  

于是决定通过从图片识别出数字的方式来完成本题  

<br> 

**先说下正统思路：**
- 模拟 `mnist` 手写数字识别，收集数据、训练模型，然后进行数字识别即可
- 数据的收集和标注也很简单，本题同一页面数字是不会变的，只要对同一页面进行反复请求即可  
  根据 `background-position-x` 和 `background-position-y` 和宽高对雪碧图进行裁剪、统一尺寸、灰度等处理  
  标注则因为同一页数字不便，自己手动完成映射即可  
  ```python
    # 以第一页为例
    # 第一页数字初始值（固定值）
    num_li = [
        2, 8, 2,
        1, 0, 3,
        3, 0, 8,
        9, 7,
        2, 6, 9,
        2, 3, 9,
        2, 7, 9,
        3, 3, 3,
        2, 1, 8,
        1, 8, 2,
        1, 8, 9,
        2, 0, 3
    ]
  ```
 
<br>  
<br>  

**再来是旁门左道（本次完成题目使用）：**
- 首先还是要根据 `background-position-x` 和 `background-position-y` 和宽高对雪碧图进行裁剪获得单个数字图片
- 然后我们把一组数字图片组合起来看（如 `282` 由 `2`、`8`、`2` 三张图片组成），这像是啥？
- 这不就是纯数字的验证码？？根据数字位数的不同，**不过是不等长的数字验证码罢了**！
- 对这种简单的验证码，我恰巧又知道 python 有个很强的第三方库 [ddddocr](https://github.com/sml2h3/ddddocr) ，这基本可完美处理
- 有个小问题就是使用 `ddddocr` 需要处理下识别出非纯数字结果的情况（毕竟人家不是专门识别数字的 = =）
- 解题方式一样很简单，对同一页面请求多次，出现多次同样的识别结果即认为该页识别正确  
  （即使自己训练模型，为保证准确率，肯定也要这样操作）  
  最后汇总计算即可
  
<br> 

最后，本文代码传送门 [click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_011.py)   
本脚本在 **1核2G** 的云主机上约用时 3.5h  
若想提高速度，降低同一页面同一识别结果出现次数判断（默认5次）即可