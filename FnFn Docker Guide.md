## 环境设置

### FnFnCoreWallet Release

#### 安装docker-ce

官方安装文档：https://docs.docker.com/install/

#### 制作镜像

```sh
cd $workbench/FnFnCoreWallet/
sudo docker build --rm -f "Dockerfile" -t fnfncorewallet:latest .
```

#### 启动容器

```sh
sudo docker run --rm -d -p 4306:3306/tcp -p 43060:33060/tcp -p 7811:6811/tcp -p 7812:6812/tcp -p 7815:6815/tcp fnfncorewallet:latest
```

#### 进入容器

```sh
sudo docker exec -it 587eae6c86f1c10953a6208f5da8aa6d52bb0a313a78a18d64c5f8bafc59c257 /bin/sh -c "[ -e /bin/bash ] && /bin/bash || /bin/sh"
```

### 超级节点测试

超级节点使用docker compose进行编排

#### 安装docker-compose

```sh
sudo pip install -U docker-compose
```

#### 本地生成multiverse镜像

```sh
cd $workbench/FnFnCoreWallet/docker
sudo docker-compose build
```

#### 生成mysql镜像并运行db容器

```sh
cd $workbench/FnFnCoreWallet/docker
sudo docker-compose up db
```

该mysql实例的访问地址为：127.0.0.1:13309，root无密码登录。

#### 运行节点

```sh
sudo docker-compose up root
```

