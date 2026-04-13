# Docker学习

## Linux指令

### sudo模式

使用这个后面的指令就不用写sudo了

```shell
sudo -i
```

### vim操作

在vim编辑器中，按ESC退出编辑模式，输入wq，表示write和quit，写入并退出，按回车执行操作

### 创建目录

```shell
sudo mkdir 目录名
```

如果要创建多级目录

```shell
sudo mkdir -p /目录名1/目录1-1
```

### 创建文件

```shell
sudo vi xx.xx
```

比如说，我要创建一个html文件

```shell
sudo vi index.html
```

### 查看当前绝对目录

pwd





## docker指令

### 重启

```shell
sudo service docker restart
```

### 拉取镜像

```shell
sudo docker pull 镜像名
```

实际上不需要拉取，直接使用docker run会自动检查，如果没有就自行pull

### 查看所有镜像

```shell
sudo docker images
```

### 运行镜像 -d

阻塞窗口式运行

```shell
sudo docker run 镜像名
```

不阻塞窗口 detache mode

```shell
sudo docker run -d 镜像名
```

### 查看运行状态

#### 正在运行

```shell
sudo docker ps
```

#### 查看所有，运行以及停止的

```shell
sudo docker ps -a
```

### 停止容器 stop

```shell
sudo docker stop 镜像id
```

### 重启容器 start

这个启动就不需要最开始run的参数，因为docker已经为我们保留了，直接start就行

```shell
docker start 容器id
```

### 删除镜像

rmi=remove images

```shell
sudo docker rmi id或者镜像名
```

### 删除容器 -f

注意容器删除是rm

```shell
sudo docker rm id
```

如果容器正在运行，则需要加个-f，进行强制删除

```shell
sudo docker rm -f 容器id或者名字
```



### 端口映射 -p

docker内部网络与宿主机的网络隔离，如果启动nginx服务，在宿主机浏览器输入localhost:80，无法访问到在docker启动的nginx服务

![image-20260412152346440](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260412152346440.png)

如果需要访问，则需要进行端口映射：

```shell
sudo docker run -p 宿主机端口：容器内端口 镜像名
```

比如说，nginx默认端口为80，那么容器内端口就是80，那么只需要指定一个宿主机端口，就能在宿主机访问到对应的nginx服务。比如说：

我指定通过宿主机的81端口访问nginx的80端口

```shell
sudo docker run -p 81:80 nginx
```

在浏览器中输入：http://localhost:81/

得到![image-20260412153107516](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260412153107516.png)

### 挂载卷 -v

```shell
sudo docker run -v 宿主机目录：docker目录
```

将宿主机目录和docker目录的文件进行对应，对宿主机目录文件的修改也会影响到docker目录的文件，反之亦然。

依旧以nginx为例：

创建一个宿主机目录：

这个目录随便，想怎么命名怎么命名，只需要里面创建的文件和对应docker目录中的文件是一样的

```shell
sudo docker mkdir /website/html
```

创建一个html文件

```shell
sudo vi index.html
```

编辑保存即可。

启动容器

-d依旧是 分离模式运行

-p进行端口映射 /website/html下的文件，对应/usr/share/nginx/html下的文件

```shell
sudo docker run -d -p 81:80 -v /website/html:/usr/share/nginx/html nginx
```

运行之后访问localhost:81，得到

![image-20260412155722252](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260412155722252.png)

以上的方式被称为绑定挂载

### 命名挂载

以上的方式需要自己指定目录，还可以通过名称的方式指定

创建卷

```shell
docker volume create 卷名
```

继续以nginx为例

```shell
docker volume create nginx_html
```

运行

```shell
docker run -d -p 81:80 -v nginx_html:/usr/share/nginx/html nginx
```

查看这个卷在宿主机的具体位置

```
docker volume inspect nginx_html
```

显示：

```
root@cao:~# docker volume inspect nginx_html
[
    {
        "CreatedAt": "2026-04-12T16:05:15+08:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/nginx_html/_data",
        "Name": "nginx_html",
        "Options": null,
        "Scope": "local"
    }
]

```

页面：

![image-20260412160941768](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260412160941768.png)

可以看到，页面为nginx的默认页面，命名挂载的方式将原始docker的文件复制到了宿主机对应的目录中，而绑定挂载不是这样。

### 卷操作

#### 查看创建的卷

```she
docker volume list
```

#### 删除指定卷

```
docker volume rm 卷名
```

#### 删除没用任何容器在使用的卷

```
docker volume prune -a
```

### -e 传递环境变量

### --name 自定义容器名

依旧以nginx为例

```
docker run -d --name my_nginx_1 nginx
```

![image-20260412162216020](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260412162216020.png)

如果我们要删除，直接 rm名字即可

### -it --rm 容器调试

-it 让我的控制台进入容器

--rm 容器停止时自动删除容器

### --restart 重启策略

--restart always 即容器停止之后立刻重启，比如说

```
docker -d --restart always 容器名
```

--restart unless-stopped 跟always差不多，但是如果是手动停止，就不会重启

### create 创建容器

创建容器，但是不直接运行，与run不同

```shell
docker create 镜像名
```

### 容器结构

![image-20260413162842723](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260413162842723.png)

容器本身就相当于一个小型的linux系统，只是为了限制大小，可能缺乏一些Linux常用的工具

### exec

使用exec，进入容器内部执行linux命令

如

### exec -it

进入正在运行的容器内部，获得一个交互式的命令行环境,比如说

```
docker exec -it my_nginx /bin/sh
```

查看容器系统

```shell
cat /etc/os-release
```

容器内下载vim

```
apt intsall vim
```

## docker打包

创建一个python程序

![image-20260413190552533](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260413190552533.png)

main.py

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}


if __name__ == "__main__":
    import uvicorn

    uvicorn.run(app, host="0.0.0.0", port=8000)

```

requirements.txt

```txt
fastapi
uvicorn
```

编写Dockerfile文件

FROM 表示从哪个镜像源

WORKDIR 表示在哪个目录工作

COPY 表示将本机该处的文件复制到WORKDIR .代表本目录，后一个代表WORK

RUN 表示在镜像内执行的命令

EXPOSE 表示向向外暴露的端口

CMD 一个Dockerfile只允许有一个cmd，表示执行的指令

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 8000

CMD ["python3","main.py"]

```

打包 build

```
sudo docker build -t docker_test .
```

运行

```
sudo docker run -d -p 8001:8000 --name docker_test docker_test
```

访问浏览器

![image-20260413193939586](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260413193939586.png)

## docker网络结构 --network

![image-20260413195243633](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260413195243633.png)

使用Host模式，可以直接让容器共享宿主机的网络，可以直接通过宿主机的ip地址访问容器





![image-20260413195317961](C:\Users\15380\AppData\Roaming\Typora\typora-user-images\image-20260413195317961.png)

如指定network为Host时

```
sudo docker run -d --network host nginx
```

查看子网

```
docker network list
```

## docker compose

打包不同容器

在编号的yml文件处，启动这个Yml文件定义的所有容器

```
docker compose up
```

也可在后面加-d参数，也是detached

同理要停止且删除

```
docker compose down
```

停止不删除

```
docker compose stop
```

启动

```
docker compose start
```

