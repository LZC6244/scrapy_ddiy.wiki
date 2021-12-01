### GlidedSky 爬虫实现
网站主页：http://www.glidedsky.com/  
需要注册，登录后可看题目。  
本系列爬虫默认使用 scrapy 完成。
#### 关于cookie
为了避免频繁手动抓包获取 cookie 的繁琐  
写了个[脚本](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/get_glided_sky_cookie.py)自动获取 cookie 并将 cookie 存入Redis 方便调试  
写了个中间件用于判断 cookie 是否失效

#### 共勉
**不要为了刷项目而做**，这是舍本逐末，做项目是为了提升自我。  
- 比如 cookie ，这就是潜在的练习（而且不试试你怎么知道这个难不难呢？）  
- 比如同一个爬虫，你只是抓取到了数据，而别人还处理了一系列异常（如cookie失效，如何提醒开发者，如何保证数据正确性，重试？。。。）
- ...

#### 通关记录
- [GlidedSky 爬虫 基础1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%9F%BA%E7%A1%801)
- [GlidedSky 爬虫 基础2](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%9F%BA%E7%A1%802)
- [GlidedSky 爬虫 ip反爬1和2](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-ip%E5%8F%8D%E7%88%AC1%E5%92%8C2)
- [GlidedSky 爬虫 JS加密1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-JS%E5%8A%A0%E5%AF%861)
- [GlidedSky 爬虫 雪碧图1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E9%9B%AA%E7%A2%A7%E5%9B%BE1)
- [GlidedSky 爬虫 雪碧图2](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E9%9B%AA%E7%A2%A7%E5%9B%BE2)
- [GlidedSky 爬虫 CSS反爬](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-CSS%E5%8F%8D%E7%88%AC)
- [GlidedSky 爬虫 字体反爬1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%AD%97%E4%BD%93%E5%8F%8D%E7%88%AC1)
- [GlidedSky 爬虫 字体反爬2](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E5%AD%97%E4%BD%93%E5%8F%8D%E7%88%AC2)
- [GlidedSky 爬虫 验证码1](https://github.com/LZC6244/scrapy_ddiy/wiki/GlidedSky-%E7%88%AC%E8%99%AB-%E9%AA%8C%E8%AF%81%E7%A0%811)
- GlidedSky 爬虫 验证码2 （网站故障无法做题）


![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/gidedsky/glidedsky_pass.png)