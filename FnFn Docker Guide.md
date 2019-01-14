## FnFnCoreWallet Release

### 安装docker-ce

官方安装文档：https://docs.docker.com/install/

### 自行制作镜像

```sh
cd $workbench/FnFnCoreWallet/docker
sudo docker build --rm -f "Dockerfile" -t fnfncorewallet:latest .
sudo docker tag fnfncorewallet:latest fissionandfusion/fnfncorewallet:latest
```

### 从dockerhub拉取官方镜像

```sh
sudo docker pull fissionandfusion/fnfncorewallet
```

官方dockerhub地址：https://hub.docker.com/r/fissionandfusion/fnfncorewallet

### 启动容器

启动容器但是不起动multiverse应用：

```sh
sudo docker run --rm -d --name fnfn -v $(pwd)/fnfn:/home/fnfn -v $(pwd)/data:/var/lib/mysql -p 4306:3306 fissionandfusion/fnfncorewallet:latest tail -f /dev/null
```

启动容器并按默认配置启动multiverse：

```sh
sudo docker run --rm -d --name fnfn -v $(pwd)/fnfn:/home/fnfn -v $(pwd)/data:/var/lib/mysql -p 4306:3306 fissionandfusion/fnfncorewallet:latest
```

启动容器并按命令行启动multiverse：

```sh
sudo docker run --rm -d --name fnfn -v $(pwd)/fnfn:/home/fnfn -v $(pwd)/data:/var/lib/mysql -p 4306:3306 fissionandfusion/fnfncorewallet:latest multiverse -addnode=192.168.199.50 -port=6811
```

启动容器但不手动映射host存储：

```sh
sudo docker run -d --name fnfn -p 4306:3306 fissionandfusion/fnfncorewallet:latest tail -f /dev/null
```

### 进入容器

```sh
sudo docker exec -it fnfn /bin/sh -c "[ -e /bin/bash ] && /bin/bash || /bin/sh"
```

### 退出容器

```sh
sudo docker container stop fnfn
```



