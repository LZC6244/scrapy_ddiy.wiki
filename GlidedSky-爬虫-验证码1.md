### 题目链接
http://www.glidedsky.com/level/crawler-captcha-1

`某讯滑块` `webpack`

#### 思路
- 抓包发现数据 url ：http://www.glidedsky.com/level/web/crawler-captcha-1?page=1&ticket=xxxx&rand_str=xxx  
  加密字段为 `randstr` 和 `ticket` （废话，这很明显）
- 上述两个字段来源于：https://t.captcha.qq.com/cap_union_new_verify
  - 该 url 主要加密字段解析：
    - sess：来自 https://t.captcha.qq.com/cap_union_new_show
      - sess：来自 https://t.captcha.qq.com/cap_union_prehandle
    - ans：滑块框最终位置 left ， top 为 spt
    - collect：加密后轨迹（本滑块对轨迹无甚校验）
    - eks：加密 tdc 信息
- 获取滑块缺口位置：我这里使用的是 [yolo v5](https://github.com/ultralytics/yolov5)
- 滑块初始位置 x 坐标为固定值，抓包获取后可写死
- 滑块初始坐标和滑块缺口位置 x 坐标差值可得到滑块需要移动的距离
- 滑块鼠标初始值在下方滑块（拖滑块那里）区域内即可
- 剩下的问题不大，看代码即可

#### yolo v5 数据
训练、验证数据我是写了个 selenium 脚本获取的，需要的话可以自取  

下载后防止 **yolo v5** 相应路径即可

- [训练数据](https://www.aliyundrive.com/s/KrBa3MPFHHJ)
- [验证数据](https://www.aliyundrive.com/s/92ztLHoXrJz)
- [训练好的模型](https://www.aliyundrive.com/s/J1SmZYxUXZA)


最后，本文代码传送门 [click here](https://github.com/LZC6244/scrapy_ddiy/blob/master/scrapy_ddiy/spiders/GlidedSky/glided_sky_010.py)