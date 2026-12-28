---
title: Windows Docker安装与使用
published: 2026-12-20
pinned: false
description: Windows Docker安装与使用
tags: [stack]
image: 'api'
category: stack
slug: windows-docker-ref
draft: false
---

## Docker Desktop 安装

参考：https://www.bilibili.com/video/BV1VJqGBUEFm

客户端下载地址：https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe

`安装时选择wsl` **安装好后更改image路径**

## 设置

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com",
    "https://xxxxx.mirror.aliyuncs.com"
  ]
}
```

**一开始不要设置镜像** 直接代理下载镜像即可 因为镜像仓库可能没有对应的镜像

## Milvus安装

参考：[docker desktop安装教程](https://blog.csdn.net/2303_80828979/article/details/160235606)

[Releases · milvus-io/milvus](https://github.com/milvus-io/milvus/releases#release-v2.6.27)

下载docker构建文件

然后本地创建一个目录存放milvus，`没有目录的话自己创建`

```
D:\docker\milvus
├── conf
├── db
├── logs
├── pic
├── volumes
├── wal
└── docker-compose.yml
```

然后docker构建镜像，拉取服务

```
docker compose up -d
```

这一步可能需要代理，下载有点久，需要耐心等待

下载好之后，可以查看到milvus的相关服务：`minio` `etcd` `standalone`

```
docker compose ps
```

浏览器打开：[Milvus Management WebUI](http://localhost:9091/webui/)

能访问说明milvus安装成功

### Attu向量数据连接工具

[Release Attu v3.1.0 · zilliztech/attu](https://github.com/zilliztech/attu/releases/tag/v3.1.0)

## Ali镜像获取

https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors

## Docker常见命令

```
docker build -t aliyun-xxx-xx-subsystem-server.jar:v2.2 .
docker images | grep system
```

