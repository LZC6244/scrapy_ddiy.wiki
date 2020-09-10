**Q:**&nbsp;&nbsp;&nbsp;&nbsp;为什么 spider.process_parsed_item 方法要默认生成 _id 或者说主键？  
**A:**&nbsp;&nbsp;&nbsp;&nbsp;默认通过请求生成 _id 可以一定程度上避免库中出现重复数据，污染原有数据。  
