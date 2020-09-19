# 为 Redis 加载 RedisBloom 模块

## 方法一
通过 docker ，以下是官方提供的 docker 镜像
```bash
docker run -p 6379:6379 --name redis-redisbloom redislabs/rebloom:latest
```

## 方法二
通过编译安装的方式
- 编译安装
    ```bash
    git clone https://github.com/RedisBloom/RedisBloom.git
    cd redisbloom
    make
    ```
- Redis 加载模块
```bash
# 命令行方式
# 如：/path/to/redis-server --loadmodule /path/to/redisbloom.so INITIAL_SIZE 400 ERROR_RATE 0.004 OPT1 XXX ...
/path/to/redis-server --loadmodule /path/to/redisbloom.so

# 配置文件方式
loadmodule /path/to/redisbloom.so OPT1 OPT2 ...
```

## 参考文档
- https://oss.redislabs.com/redisbloom/Quick_Start/
- https://oss.redislabs.com/redisbloom/Configuration/