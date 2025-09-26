## Docker

Docker 一种容器解决方案。Docker 会把项目和项目的依赖，包括运行环境等，都打包到一个文件中。运行这个文件，会生成一个虚拟容器，项目就在这个虚拟容器里运行。

### 概念

**Docker 有三个核心概念：镜像（Image）、容器（Container） 和仓库（Repository）。**

Docker 会把应用程序及其依赖，都打包在名为镜像（Image）的文件中。Docker 镜像是一个特殊的文件系统，除了提供容器运行时所需的程序、库、资源、配置等文件外，还包含了一些为运行时准备的一些配置参数（如匿名卷、环境变量、用户等）。镜像不包含任何动态数据，其内容在构建之后也不会被改变。

而镜像（Image）和容器（Container）的关系，就像是面向对象程序设计中的类和实例一样，**镜像是静态的定义，容器是镜像运行时的实体。容器可以被创建、启动、停止、删除、暂停等。**

![image.png](./assets/docker1.webp)

容器的实质是进程，但与直接在宿主执行的进程不同，容器进程运行于属于自己的独立的命名空间。因此容器可以拥有自己的 root 文件系统、自己的网络配置、自己的进程空间，甚至自己的用户 ID 空间。容器内的进程是运行在一个隔离的环境里，使用起来，就好像是在一个独立于宿主的系统下操作一样。

在本地制作好镜像后，我们可以将镜像推送到远程仓库（Repository）。仓库分为公开仓库和私有仓库，最大的公开仓库是 Docker 的官方仓库 [Docker Hub](https://link.juejin.cn/?target=https%3A%2F%2Fhub.docker.com%2F)。这一点跟 Git 就很相似了，最大的 Git 公开仓库是 GitHub。

### 1、项目Dockerfile（http://oak-devops-ui.autel.com/publish-configuration-info/project/12023）

`Dockerfile` 是一个文本文件，用于定制镜像文件。其内的每一行都是一句指令（Instruction）。完整的指令和其含义可以参考 [Dockerfile reference](https://link.juejin.cn/?target=https%3A%2F%2Fdocs.docker.com%2Fengine%2Freference%2Fbuilder%2F%23dockerfile-reference)。

```Dockerfile
#基础镜像选择：FROM 用于指定基础镜像。所谓定制镜像，那一定是以一个镜像为基础，在其上进行定制。而 FROM 就是指定 基础镜像，因此一个 Dockerfile 中 FROM 是必备的指令，并且必须是第一条指令。有可以直接拿来使用的服务类的镜像，如 nginx、redis、mongo、mysql、httpd、php、tomcat等；也有一些方便开发、构建、运行各种语言应用的镜像，如 node、openjdk、python等。
FROM harbor.autel.com/common/node:18.19.0-alpine  

#设置工作目录：WORKDIR用于指定 Docker 的工作目录。如该目录不存在，WORKDIR 会帮你建立目录。
WORKDIR /app 

#更新包管理器并安装curl：RUN apk update && apk add curl 使用Alpine的包管理器apk来更新软件包列表，并安装curl工具。
RUN apk update && apk add curl

#复制文件：将当前上下文目录中的所有文件复制到容器内的 /app 目录。COPY 用于将文件拷贝到 Docker。第一个表示源路径，第二个表示目标路径。目标路径可以是容器内的绝对路径，也可以是相对于工作目录的相对路径，而工作目录可以用 WORKDIR 指令来指定。
COPY . /app

#RUN 用于执行命令行命令。安装依赖：安装项目依赖、接着全局安装 pm2（Node.js应用进程管理器）并安装 pm2-logrotate（用于日志轮转的pm2插件）。
RUN npm install && \
    npm install -g pm2 && \
    pm2 install pm2-logrotate 
    
#再次复制文件：COPY . . 这行代码看起来是多余的，因为它再次将当前上下文的所有文件复制到当前工作目录（由于之前已经设置了WORKDIR为/app，所以这里也是复制到/app）。这可能会覆盖之前步骤中的更改，通常这不是推荐的做法。
COPY . .

RUN npm run build

#删除不必要的文件：切换到 /app 目录并删除一系列不需要的文件和目录，以减小镜像大小。
RUN cd /app; rm -rf cicd.py      githook       nacosclient.py    skywalking          skywalking_for_gateway_801_bak config.yaml  jmx_exporter  requirements.txt  skywalking_801_bak  sonar

#暴露端口：EXPOSE 8000 暴露容器的8000端口，以便外部可以访问在这个端口上运行的服务。EXPOSE 用于声明容器运行时提供服务的端口。不过这只是一个声明，在容器运行时并不会因为这个声明应用就会开启这个端口的服务。但可以帮助镜像使用者理解这个镜像服务的守护端口，以方便配置映射。
EXPOSE 8000

#设置入口点：ENTRYPOINT ["sh", "-c", "npm run start -- -p 8000"] 设置容器启动时要执行的命令。这里使用sh来执行 npm run start 命令，并传递 -p 8000 参数来指定服务运行的端口。
ENTRYPOINT ["sh", "-c", "npm run start -- -p 8000"]
```

<img src="./assets/image-20240905095205664.png" alt="image-20240905095205664" style="zoom:450%;" />

### 2、进入项目根目录，运行命令，构建镜像文件：

Jenkins Pipeline的构建日志

```ini
-------------------------------------------------写入Dockerfile文件-----------------------------------------------------------------
[Pipeline] writeFile
[Pipeline] readFile
[Pipeline] echo
-------------------------------------------------Build Image-------------------------------------------------------------------------
[Pipeline] sh
+ git rev-parse --short HEAD
[Pipeline] echo
-------------------------------------------------Build Image-------------------------------------------------------------------------
[Pipeline] sh

# 使用一个基础镜像，从仓库拉取的nginx镜像。-t 参数用来指定镜像文件的名字，后面还可以用冒号指定标签。如果不指定，默认的标签就是 latest。最后面还有一个 .，用于指定上下文路径。
# 1、docker build 看似是在本地构建，其实是在服务端，也就是在 Docker 引擎中构建的，所以构建的时候需要加速器。2、为了能够让服务端知道本地文件的位置，就需要指定上下文路径（也就是最后的 .），Docker 会将路径下的所有内容打包，然后上传给 Docker 引擎。这样 Docker 引擎收到这个上下文包后，展开就会获得构建镜像所需的一切文件
+ docker build --pull -t harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750 .
#0 building with "default" instance using docker driver

#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile: 213B done
#1 DONE 0.0s

#2 [internal] load .dockerignore
#2 transferring context: 2B done
#2 DONE 0.1s

#3 [auth] common/nginx:pull token for harbor.autel.com
#3 DONE 0.0s

#4 [internal] load metadata for harbor.autel.com/common/nginx:1.25.1-alpine3.17
#4 DONE 0.1s

#5 [1/3] FROM harbor.autel.com/common/nginx:1.25.1-alpine3.17@sha256:ae5ba6c125e79f0b07153aa77216e6ba6141120ccb13d86278c7d4a3cb63a9b3
#5 DONE 0.0s

#6 [internal] load build context
#6 transferring context: 9.46MB 0.0s done
#6 DONE 0.1s

#7 [2/3] RUN mkdir -p /log; mkdir -p /www/html/dist
#7 CACHED

#8 [3/3] COPY ./dist /www/html/dist
#8 DONE 0.5s

#9 exporting to image
#9 exporting layers 0.1s done
#9 writing image sha256:0724f5bee46b4ad2775afdfd024be2c746185a539e30874835363856e59a51ed done
#9 naming to harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750 done
#9 DONE 0.1s
[Pipeline] echo
-------------------------------------------------Push amd64 Image-------------------------------------------------------------------------
[Pipeline] sh
+ docker push harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750
The push refers to repository [harbor-energy.auteltech.cn/dev/gragph-dataflow]
c4b56e98dc73: Preparing
4771733c2f61: Preparing
abaf9665d5d7: Preparing
6ec20fc79771: Preparing
6f2a9eaf22e9: Preparing
b938c7b9f1b5: Preparing
de91f65bcbc4: Preparing
ba960ae476af: Preparing
604cbedf1215: Preparing
36b50b131297: Preparing
b938c7b9f1b5: Waiting
de91f65bcbc4: Waiting
36b50b131297: Waiting
ba960ae476af: Waiting
604cbedf1215: Waiting
6ec20fc79771: Layer already exists
6f2a9eaf22e9: Layer already exists
abaf9665d5d7: Layer already exists
de91f65bcbc4: Layer already exists
ba960ae476af: Layer already exists
b938c7b9f1b5: Layer already exists
4771733c2f61: Mounted from dev/oper-vue
604cbedf1215: Layer already exists
36b50b131297: Layer already exists
c4b56e98dc73: Pushed
20240905091513-fda5750: digest: sha256:08d1d1bb1a5059d6f460a14a8be6bb584724fd586b36bb24750ae1acf6fd6cb4 size: 2407
[Pipeline] echo
-------------------------------------------------delete local Image-------------------------------------------------------------------------
[Pipeline] sh
+ docker rmi harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750
Untagged: harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750
Untagged: harbor-energy.auteltech.cn/dev/gragph-dataflow@sha256:08d1d1bb1a5059d6f460a14a8be6bb584724fd586b36bb24750ae1acf6fd6cb4
Deleted: sha256:0724f5bee46b4ad2775afdfd024be2c746185a539e30874835363856e59a51ed
[Pipeline] echo
harbor-energy.auteltech.cn/dev/gragph-dataflow:20240905091513-fda5750
[Pipeline] echo
-------------------------------------------------build Image end-------------------------------------------------------------------------
[Pipeline] }
[Pipeline] // script
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (cdn)
Stage "cdn" skipped due to when conditional
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (clearDir)
[Pipeline] script
[Pipeline] {
[Pipeline] deleteDir
[Pipeline] echo
清理构建空间结束
[Pipeline] }
[Pipeline] // script
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Declarative: Post Actions)
[Pipeline] echo
```

### 3、有了镜像，我们开启一个容器运行我们的项目：

```ini
#-p 用于指定端口映射，这里的意思是将容器的 3000 端口映射到主机的 4000 端口
docker run -p 4000:3000 next-docker-learn-demo:0.0.1
```

### Docker Compose

Next.js 容器与 Redis 容器是相互隔离的。为此，我们需要实现容器互联。Docker 推荐将容器加入自定义的 Docker 网络的方式来连接多个容器。

如果一个个管理容器，着实有点麻烦，Docker 提供了 [Docker Compose](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fdocker%2Fcompose%3Ftab%3Dreadme-ov-file%23docker-compose-v2) 用于容器的管理。使用 Compose，你只需要通过一个单独的 `docker-compose.yml`文件就可以定义一组相关联的应用容器。

```ini
#运行这个命令，它会尝试自动完成包括构建镜像、（重新）创建服务、启动服务，并关联服务相关容器的一系列操作。大部分时候都可以直接通过该命令来启动一个项目。
docker-compose up
```

###  数据持久化

实现redis数据持久化

可以将容器里的数据库数据同步到主机的文件中。Docker 提供了名为数据卷（volumes）的功能，它会将数据存在主机文件系统的某个区域，该区域由 Docker 来进行管理，其他非 Docker 程序不要乱动其中的数据。