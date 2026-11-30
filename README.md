# Puter for TerraMaster TOS


## 应用信息

- 上游项目：https://puter.com/
- Docker 镜像：`heyputer/puter:main`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker run -d --name puter --restart unless-stopped -e TZ=Asia/Shanghai heyputer/puter:main
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

