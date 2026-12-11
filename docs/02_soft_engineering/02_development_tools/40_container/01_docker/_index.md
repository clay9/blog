+++
title = "Docker"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 功能 {#功能}

---


### docker vs 虚拟机 {#docker-vs-虚拟机}

之前以为docker容器就是简约版本的虚拟机, 所以一直想把不同的软件融合到一个镜像中 <br/>
现在2020.6.21 发现上面的想法是错误的. 现在的认知: <br/>

1.  docker是对于app(单个软件)的封装 <br/>
2.  多个软件协同合作的正确方式, 应该是建立多个互相关联的容器, 而不是企图把所有的软件放到一个容器中 <br/>

---


## 配置 {#配置}

1.  代理配置 <br/>
    国内无法访问dockerhub, 需要配置代理使用. <br/>
    docker的代理需要单独配置, 使用全局代理无效(不知道为什么TODO). <br/>
    代理需要http和https都要配置, 否则会导致奇怪问题, 比如卡登陆等. <br/>
    ![](proxy.png) <br/>

---


## 使用 {#使用}

[推荐阅读教程](https://www.runoob.com/docker/docker-container-connection.html) <br/>

---


### image {#image}

| cmd              | desc                             |
|------------------|----------------------------------|
| docker search    | search image                     |
| docker pull      | pull image                       |
| docker run       | image =&gt; container (实例化)   |
| docker save,load | image =&gt; file, file=&gt;image |
| docker commit    | container =&gt; image            |
| docker tag       | image tag 修改名字               |
| docker push      | push image to dockerhub          |

---


### container {#container}

| cmd                                  | desc                |
|--------------------------------------|---------------------|
| docker container ls                  | list containers     |
| docker container start,stop, restart |                     |
| docker container attach              | attach to container |
| docker container exec                | enter container     |

---


### host &amp;&amp; docker container {#host-and-and-docker-container}

| cmd       | desc    |
|-----------|---------|
| docker cp | like cp |

---


### docker network {#docker-network}

通过指令docker network可以查看 docker中的网桥信息 <br/>
网桥可以使多个容器组件局域网 <br/>

1.  容器可以在创建之前选择网桥 <br/>
    ```shell { linenos=true, linenostart=1 }
    docker create --name [容器名称] --network [网桥名称] [镜像名称]
    ```
2.  容器也可以在运行状态时 选择网桥 <br/>
    ```shell { linenos=true, linenostart=1 }
    docker network connect [网桥名称] [容器名称]
    ```

---


### volume {#volume}

| cmd                   | desc                              |
|-----------------------|-----------------------------------|
| docker volume crate   | 创建新卷. 新卷默认使用local驱动, 可通过-d来指定不同驱动 |
| docker volume ls      | list all volumes                  |
| docker volume inspect | show volume details               |
| docker volume prune   | 删除未被容器或者服务副本使用的全部卷 |
| docker volume rm      | delete volume                     |

---


## Dockerfile &amp;&amp; docker-compose {#dockerfile-and-and-docker-compose}

Dockerfile -- 对镜像的管理, 可以安装并修改镜像 (类比C++中的class) <br/>
docker-compose -- 对容器的管理, 可以指定使用哪个容器, 并能修改容器 (类比C++中的对象实例) <br/>

---


### Dockerfile {#dockerfile}

1.  COPY <br/>
    
    ```text
    COPY src tag
    ```
    
    如果tag不存在, 则会创建, 类似mkdir -p <br/>
    
    -   如果src或tag为目录, 则必须以/结尾 <br/>
    -   src为目录, 复制的时候src自身不会被复制, 只会复制其里面所有子文件 <br/>

---


### docker-compose {#docker-compose}

docker-compose 是一个指令, docker-compose.yml是其配置文件. <br/>
docker-compose -h查看用法 <br/>

---


## 小技巧 {#小技巧}

1.  使用镜像的时候, 不一定要做成容器. 可以直接使用 <br/>
    
    ```text
    docker run -it image_name
    ```
2.  镜像漏洞排查 <br/>
    
    ```text
    docker scan
    ```

