### 题目链接 
http://match.yuanrenxue.com/match/13

### 解题思路
1. 抓包发现有两次额外的请求，且发现 cookie 关键字段为 `yuanrenxue_cookie`

    ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/013/20201124211139.png)  

2. 依次向上查看那两个额外的请求，第二个请求响应是个 document ，显然不是在此生成关键 cookie ；发现 Chrome 看不了第一个请求

    ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/013/20201124211257.png)  

3. 决定换个浏览器试试，这里使用 Firefox ，可以看到就是第一个请求生成关键 cookie `yuanrenxue_cookie`

    ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/013/20201124211614.png)  

4. 这里第3步使用也可以选择使用发包工具测试譬如 postman 或者 fiddler ，这里我使用的是 fiddler

    ![](https://raw.githubusercontent.com/wiki/LZC6244/scrapy_ddiy/imgs/yuanrenxue/013/20201124211413.png) 

5. 这段 cookie 生成较简单，随意处理即可，在这里我选择的使用正则匹配出来


最后，本文 [python 解题代码传送门](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/yuanrenxue/yuanrenxue_013.py)