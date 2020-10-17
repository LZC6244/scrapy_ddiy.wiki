### GlidedSky 爬虫实现

#### 关于cookie
为了避免频繁手动抓包获取 cookie 的繁琐  
写了个[脚本](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/get_glided_sky_cookie.py)自动获取 cookie 并将 cookie 存入 Redis 方便调试（直接运行即可）  
写了个中间件用于判断 cookie 是否失效

#### 共勉
**不要为了刷项目而做**，这是舍本逐末，做项目是为了提升自我。  
- 比如 cookie ，这就是潜在的练习（而且不试试你怎么知道这个难不难呢？）  
- 比如同一个爬虫，你只是抓取到了数据，而别人还处理了一系列异常（如cookie失效，如何提醒开发者，如何保证数据正确性，重试？。。。）
- ...

#### 已完成爬虫题目目录
- [爬虫-基础1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%9F%BA%E7%A1%801)
- [爬虫-基础2](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%9F%BA%E7%A1%802)