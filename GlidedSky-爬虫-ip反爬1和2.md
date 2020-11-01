### 题目链接
IP 反爬题目 1 和 2 统合  
http://www.glidedsky.com/level/crawler-ip-block-1  
http://www.glidedsky.com/level/crawler-ip-block-2



#### 思路
IP 反爬，没什么难点，关键在于拥有代理 IP。  

###### 细节部分
1. 怎么设置代理呢？答案当然是使用下载中间件。
2. 使用的 IP 遭到屏蔽怎么办？譬如测试阶段使用过该IP，再次运行403。  
   此时就需要更换 IP 进行重试，并且是无限重试，因为题目是求所有网站数字和，意味着不能漏抓
3. 获取 IP 时的间隔。即使是购买的代理，也不意味着短时间内能提供大量不重复的、可使用的 IP。
4. 处理使用代理时遇到的异常，譬如超时异常、代理失效等。
5. 中间件优先级问题，因为在中间件中 pro_response 使用到 response.body 相关检查登录状态，故中间件优先级不能高于等于 590

#### 代码传送门
1. [IP 反爬题目 1](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_003.py)
2. [IP 反爬题目 2](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_004.py)