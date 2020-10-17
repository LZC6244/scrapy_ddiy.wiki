### 题目链接
http://www.glidedsky.com/level/crawler-basic-2



#### 思路
入门爬虫，只不过网站通过分页要求构建大量请求。  
可以使用多进程、多线程、scrapy等方式完成  
题目中的页数是写死的明确告诉我们具体数字的，但是仅仅这样完成并无益处，又不是完成工作  
在这里我使用的是scrapy，且在访问首页时实时获取总页数

#### 代码传送门
[click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_002.py)