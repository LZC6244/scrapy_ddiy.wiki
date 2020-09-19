**Q:**&nbsp;&nbsp;&nbsp;&nbsp;为什么 spider.process_parsed_item 方法要默认生成 _id 或者说主键？  
**A:**&nbsp;&nbsp;&nbsp;&nbsp;默认通过请求生成 _id 可以一定程度上避免库中出现重复数据，污染原有数据。  


**Q:**&nbsp;&nbsp;&nbsp;&nbsp;为什么不直接发送钉钉预警消息，而是将其存入 Redis 后统一进行发送？  
**A:**&nbsp;&nbsp;&nbsp;&nbsp;1. 钉钉机器人默认有每分钟 20 条消息的频率限制，只有统一发送才能进行管控频率。  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. 发送钉钉预警消息时使用的是 request 请求，会阻塞爬虫。  
