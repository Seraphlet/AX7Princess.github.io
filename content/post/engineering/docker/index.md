---
description: ""
title: "Docker 学习复盘：从基本操作到自己的项目容器化"
draft: false
date: "2026-10-30T03:21:43+08:00"
slug: "docker"
categories:
 - 
tags:
 - 
image: ""
---

# Docker 学习复盘：从基本操作到自己的项目容器化

> 学习目标：能够看懂 Docker 的运行结构，管理服务器上的容器，并将自己的 Python 服务或静态网站打包成镜像进行部署。

## 一、为什么我要学习 Docker？

之前部署项目时，我已经多次使用 Docker，例如在 Ubuntu 服务器上运行各种 Web 服务。

但这些操作大多停留在执行现成命令：

```bash
docker run ...
docker compose up -d
docker ps
```

服务虽然成功运行了，但我并不完全清楚：

- 镜像和容器到底是什么关系？
- Docker 为什么不需要给每个项目单独安装运行环境？
- 我应该怎样将自己写的代码变成镜像？
- 如果删除容器，项目的数据会不会消失？
- 修改代码之后，如何更新运行中的服务？

这次学习的目标，就是从使用别人提供的 Docker 镜像，逐步过渡到**自己构建、运行和维护容器化应用**。

---

## 二、先建立 Docker 的运行模型

Docker 的核心作用，是将应用程序及其运行依赖打包成可以重复部署的环境。

传统部署 Python 项目时，可能需要在服务器上：

1. 安装指定版本的 Python。
2. 安装项目依赖。
3. 配置环境变量和运行目录。
4. 启动 FastAPI 或其他服务。
5. 处理不同项目之间的依赖冲突。

Docker 将这些步骤中的大部分转移到了镜像构建过程。

### 2.1 Docker 的基本结构

```text
              开发者
                │
        项目代码 + Dockerfile
                │
                ▼
           docker build
                │
                ▼
             Image
              镜像
                │
           docker run
                │
                ▼
            Container
              容器
                │
        ┌───────┼────────┐
        ▼       ▼        ▼
      应用进程  网络端口   数据目录
        │       │        │
        │       │        ▼
        │       │      Volume
        │       │      持久化卷
        ▼       ▼
       服务运行、对外提供接口
```

这里需要区分几个核心概念。

| 概念 | 作用 | 可以怎样理解 |
|---|---|---|
| Dockerfile | 描述镜像构建步骤 | 环境安装说明书 |
| Image（镜像） | 保存应用及其运行环境 | 可复用的运行模板 |
| Container（容器） | 镜像启动后的运行实例 | 正在执行的程序 |
| Volume（卷） | 独立保存持久化数据 | 容器外的数据仓库 |
| Docker Compose | 定义并管理一组容器 | 项目启动配置 |

**镜像不等于容器。**

同一个镜像可以启动多个容器，就像同一份 Python 程序可以运行多个进程。

容器通常共享宿主机的内核，但具有各自隔离的进程、文件系统和网络环境。因此，Docker 容器不是一台完整的虚拟机。

还需要记住：

**Docker 解决的是运行环境的一致性，不代表任何镜像都能跨 CPU 架构、操作系统内核无条件运行。**

---

## 三、Docker 基本操作

以下示例以 Ubuntu / Linux 环境为主。

### 3.1 检查 Docker

```bash
# 检查 Docker 版本
docker --version

# 检查 Compose 版本
docker compose version

# 查看 Docker 运行信息
docker info

# 查看 Docker 服务状态
sudo systemctl status docker
```

如果 Docker 已经安装并运行，就可以开始操作容器。

这里使用的是现代 Compose 命令：

```bash
docker compose
```

而不是旧式独立命令 `docker-compose`。

### 3.2 第一次运行容器

我们以 Nginx 为例。

```bash
docker run -d \
  --name demo-nginx \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

拆开理解：

| 参数 | 含义 |
|---|---|
| `docker run` | 创建并启动容器 |
| `-d` | 后台运行 |
| `--name demo-nginx` | 给容器命名 |
| `-p` | 映射端口 |
| `nginx:alpine` | 使用的镜像及标签 |

如果本地没有 `nginx:alpine` 镜像，Docker 会尝试从镜像仓库下载。

启动后，在运行 Docker 的机器上访问：

```text
http://127.0.0.1:8080
```

就可以看到 Nginx 默认页面。

### 3.3 端口映射为什么这样写？

重点是：

```bash
-p 127.0.0.1:8080:80
```

其实际含义是：

```text
宿主机
127.0.0.1:8080
      │
      │ Docker 端口映射
      ▼
容器网络
容器内部:80
      │
      ▼
Nginx 服务
```

容器内的 Nginx 监听 80 端口，但我们希望通过宿主机的 8080 端口访问它。

因此映射关系是：

```text
宿主机端口 : 容器端口
```

前面的 `127.0.0.1` 则限制了监听地址，仅供宿主机本地访问。

如果写成：

```bash
-p 8080:80
```

在常见的默认配置下，端口会绑定到宿主机的所有网络接口，可能被外部访问。

服务器上运行管理后台、个人 API 时，应当特别注意这一点。

另外，Dockerfile 中的 `EXPOSE` 只是声明容器预期使用的端口，**不会自动把端口发布到宿主机**。

### 3.4 管理容器

查看正在运行的容器：

```bash
docker ps
```

查看所有容器，包括已经停止的：

```bash
docker ps -a
```

停止容器：

```bash
docker stop demo-nginx
```

重新启动：

```bash
docker start demo-nginx
```

重启：

```bash
docker restart demo-nginx
```

删除已经停止的容器：

```bash
docker rm demo-nginx
```

如果需要强制停止并删除：

```bash
docker rm -f demo-nginx
```

这些命令操作的是容器，不是镜像。

删除容器后，原来的镜像通常仍然存在，可以继续用来创建新容器。

### 3.5 查看日志

服务启动后无法访问，最重要的第一步通常不是重新安装，而是查看日志。

```bash
docker logs demo-nginx
```

持续查看：

```bash
docker logs -f demo-nginx
```

查看最近 100 行：

```bash
docker logs --tail 100 demo-nginx
```

日志可以帮助我们确认：

- 应用是否成功启动。
- 是否缺少环境变量。
- 是否存在 Python 异常。
- 是否连接数据库失败。

### 3.6 进入运行中的容器

```bash
docker exec -it demo-nginx sh
```

其中：

- `exec`：在运行中的容器执行命令。
- `-i`：保持标准输入。
- `-t`：分配终端。
- `sh`：启动 Shell。

进入后，可以使用：

```bash
pwd
ls
ps
```

查看容器内部的文件和进程。

退出：

```bash
exit
```

退出 Shell 并不等于停止容器。

需要注意，部分精简镜像没有 Bash，因此不一定能够使用：

```bash
docker exec -it demo-nginx bash
```

### 3.7 管理镜像

```bash
# 查看本地镜像
docker images

# 下载镜像
docker pull nginx:alpine

# 删除不再被容器使用的镜像
docker rmi nginx:alpine

# 查看磁盘占用
docker system df
```

如果镜像仍被容器引用，直接删除可能失败。

至此，基本可以完成日常的容器查看、启动、停止、日志排查和清理。

---

## 四、开始将自己的 FastAPI 项目容器化

这一部分是本次学习的重点。

我们不再下载别人准备好的应用镜像，而是从自己的 Python 代码构建镜像。

### 4.1 准备项目结构

建立一个最小 FastAPI 项目：

```text
docker-study/
├── app/
│   ├── __init__.py
│   └── main.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── compose.yaml
```

先实现一个能够保存笔记的小服务，并用 SQLite 验证数据持久化。

`app/main.py`：

```python
import sqlite3
from pathlib import Path

from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Docker Study")

DB_PATH = Path("/app/data/notes.db")
DB_PATH.parent.mkdir(parents=True, exist_ok=True)


class Note(BaseModel):
    text: str


# 初始化数据库
with sqlite3.connect(DB_PATH) as conn:
    conn.execute("""
        CREATE TABLE IF NOT EXISTS notes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            text TEXT NOT NULL
        )
    """)


@app.get("/health")
def health():
    return {"status": "ok"}


@app.get("/notes")
def list_notes():
    with sqlite3.connect(DB_PATH) as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute(
            "SELECT id, text FROM notes ORDER BY id"
        ).fetchall()

    return [dict(row) for row in rows]


@app.post("/notes")
def create_note(note: Note):
    with sqlite3.connect(DB_PATH) as conn:
        cursor = conn.execute(
            "INSERT INTO notes (text) VALUES (?)",
            (note.text,)
        )
        note_id = cursor.lastrowid

    return {"id": note_id, "text": note.text}
```

这里有三个接口：

| 接口 | 功能 |
|---|---|
| `GET /health` | 检查服务是否运行 |
| `GET /notes` | 获取所有笔记 |
| `POST /notes` | 添加一条笔记 |

`requirements.txt`：

```text
fastapi
uvicorn
```

这是一个最小学习示例。实际项目应当锁定和测试依赖版本，而不是每次构建都使用不确定的最新版本。

### 4.2 编写 Dockerfile

在项目根目录创建 `Dockerfile`：

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

RUN mkdir -p /app/data

EXPOSE 8000

CMD ["uvicorn", "app.main:app",
     "--host", "0.0.0.0",
     "--port", "8000"]
```

这是 Docker 容器化最需要理解的一段配置。

我们逐条来看。

**FROM：选择基础镜像**

```dockerfile
FROM python:3.12-slim
```

表示在 Python 3.12 的精简 Linux 镜像基础上构建。

这样就不需要在宿主机上为这个项目单独配置相同的 Python 运行环境。

**WORKDIR：设置工作目录**

```dockerfile
WORKDIR /app
```

以后执行的相关命令默认在容器内部的 `/app` 目录下进行。

**COPY：复制文件**

```dockerfile
COPY requirements.txt .
```

将宿主机构建上下文中的依赖文件复制到镜像工作目录。

**RUN：构建镜像时执行**

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

这里会在镜像构建阶段安装依赖。

**CMD：容器启动时执行**

```dockerfile
CMD ["uvicorn", "app.main:app",
     "--host", "0.0.0.0",
     "--port", "8000"]
```

表示启动容器时执行 Uvicorn，运行 FastAPI 服务。

其中 `0.0.0.0` 是容器内部监听地址，并不等于宿主机一定对公网开放。

这个区别尤其重要。

### 4.3 RUN 和 CMD 的区别

这是我认为 Dockerfile 最值得记住的知识点之一。

```text
docker build
    │
    ├── FROM
    ├── WORKDIR
    ├── COPY
    └── RUN pip install
            │
            ▼
          镜像
            │
        docker run
            │
            ▼
       CMD 启动程序
            │
            ▼
        FastAPI 运行
```

可以概括为：

- `RUN`：构建镜像时执行，例如安装软件、处理文件。
- `CMD`：容器启动时执行，例如启动 Python 服务。

Dockerfile 中的很多指令会形成可缓存的构建步骤。把依赖安装和源码复制分开，可以让代码变化时尽量复用此前的依赖安装结果。

### 4.4 编写 .dockerignore

Docker 构建不应该把虚拟环境、Git 历史和密钥文件都带进去。

创建 `.dockerignore`：

```text
.git/
.venv/
venv/
__pycache__/
*.pyc
.env
.env.*
data/
*.db
```

它的作用是从构建上下文中排除这些文件。

尤其要注意 `.env` 和密钥文件：不要将真实密钥写进 Dockerfile，也不要复制进镜像。

---

## 五、构建自己的 Docker 镜像

在项目根目录执行：

```bash
docker build -t docker-study-api:1.0 .
```

拆开来看：

| 内容 | 含义 |
|---|---|
| `docker build` | 开始构建镜像 |
| `-t` | 指定镜像名称及标签 |
| `docker-study-api` | 镜像名 |
| `1.0` | 镜像标签 |
| `.` | 当前目录作为构建上下文 |

构建完成后：

```bash
docker images
```

应该可以看到自己的镜像。

这代表我们已经将：

```text
Python 基础环境
      +
项目依赖
      +
自己的代码
      +
启动方式
      │
      ▼
  Docker Image
```

组合成了一个可以重复使用的镜像。

但此时项目还没有运行，只是生成了镜像。

下一步需要创建容器。

---

## 六、使用 Docker Compose 运行自己的项目

当然，可以直接使用 `docker run` 指定镜像、端口和存储卷。

但当项目需要配置很多参数，甚至依赖 Redis、PostgreSQL 等服务时，命令会越来越长。

Docker Compose 可以将这些配置保存在一个 YAML 文件中。

### 6.1 编写 compose.yaml

```yaml
services:
  api:
    build: .
    image: docker-study-api:1.0
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - api_data:/app/data
    restart: unless-stopped

volumes:
  api_data:
```

逐项理解：

`services`：定义项目需要运行的服务。

`api`：自定义服务名称。

`build: .`：从当前项目目录里的 Dockerfile 构建镜像。

`image`：为构建结果指定镜像名称和标签。

`ports`：配置宿主机与容器之间的端口映射。

`volumes`：将数据目录挂载到持久化存储。

`restart: unless-stopped`：除手动停止外，在 Docker 支持的重启场景下自动恢复服务。

### 6.2 启动

```bash
docker compose up -d --build
```

这条命令会根据配置构建需要的镜像，并创建或启动服务。

查看状态：

```bash
docker compose ps
```

查看日志：

```bash
docker compose logs -f api
```

现在访问：

```text
http://127.0.0.1:8000/docs
```

应该能够看到 FastAPI 自动生成的 Swagger UI。

也可以在终端测试：

```bash
curl http://127.0.0.1:8000/health
```

预期返回：

```json
{"status":"ok"}
```

尝试写入一条笔记：

```bash
curl -X POST http://127.0.0.1:8000/notes \
  -H "Content-Type: application/json" \
  -d '{"text":"我的第一个 Docker 项目"}'
```

再读取：

```bash
curl http://127.0.0.1:8000/notes
```

至此，自己的 FastAPI 项目已经成功容器化并提供 HTTP 接口。

---

## 七、为什么容器的数据需要持久化？

这一部分是 Docker 学习中非常容易忽略的内容。

如果应用将 SQLite 数据库保存在容器的普通可写文件系统中：

```text
Container
   │
   └── /app/data/notes.db
```

停止再启动同一个容器，文件通常还在。

但删除这个容器后，容器自身的可写层也会被删除。重新创建一个新容器，并不会自动恢复原来的数据库文件。

所以要将重要数据放到容器生命周期之外。

### 7.1 Volume 的工作原理

我们之前在 Compose 中配置：

```yaml
volumes:
  - api_data:/app/data
```

结构变成：

```text
          Docker Host
               │
       Docker Volume
           api_data
               │
               ▼
       /app/data/notes.db
               ▲
               │
          Container
               │
           FastAPI
```

容器访问 `/app/data/notes.db`，而实际数据通过卷保存在 Docker 管理的持久化存储中。

这样重新创建容器时，只要挂载同一个卷，就可以继续使用已有的数据。

### 7.2 亲自验证数据是否持久化

先创建一条笔记，然后执行：

```bash
docker compose down
```

这个命令会停止并删除 Compose 创建的相关容器和网络。

默认情况下，**不会删除声明的命名卷**。

随后执行：

```bash
docker compose up -d
```

再访问：

```bash
curl http://127.0.0.1:8000/notes
```

如果之前写入的笔记还在，就证明数据已经独立于容器保存。

注意下面这个命令：

```bash
docker compose down -v
```

它会额外删除由当前 Compose 项目管理的相关卷，包括示例中的数据库数据。

对于真实项目，不应该随意执行。

### 7.3 Volume 和 Bind Mount

Docker 中常见的持久化方法有两种。

**Volume：由 Docker 管理**

```yaml
volumes:
  - api_data:/app/data
```

适合数据库和持久化应用数据。

**Bind Mount：直接挂载宿主机目录**

```yaml
volumes:
  - ./data:/app/data
```

表示把当前项目的 `data` 目录映射到容器的 `/app/data`。

它更适合需要直接查看、编辑宿主机文件的场景。

两者都可以持久化，但管理方式不同。

无论使用哪种方式，重要数据仍然需要独立备份。**持久化不等于备份。**

---

## 八、我修改代码以后，应该怎么更新容器？

这也是实际开发中非常高频的操作。

假设修改了：

```text
app/main.py
```

使用 Dockerfile 中的 `COPY` 构建镜像时，源码已经成为镜像的一部分。

因此，直接修改宿主机代码，运行中的容器通常不会自动更新。

标准的更新流程是：

```text
修改源码
   │
   ▼
重新构建镜像
   │
   ▼
使用新镜像重新创建容器
   │
   ▼
重新挂载已有 Volume
   │
   ▼
新代码运行，原有数据保留
```

对应命令：

```bash
docker compose up -d --build
```

Docker Compose 会根据当前配置构建镜像，并在需要时重新创建容器。

更新后再检查：

```bash
docker compose ps
docker compose logs --tail 100 api
```

如果运行异常，应先查看日志，确认是构建错误、依赖错误还是应用启动错误。

如果采用源码绑定挂载或者 Compose Watch 开发模式，代码更新行为则可能不同。

---

## 九、静态网站应该怎么容器化？

除了 Python API，我还有另一类项目：纯 HTML、CSS、JavaScript 网站。

例如个人导航页、静态工具站，以及 Hugo 构建后的博客。

这类项目不需要 FastAPI 运行环境，通常只需要一个 Web 服务器提供静态文件即可。

### 9.1 使用 Nginx

假设网站结构：

```text
my-web/
├── index.html
├── css/
├── js/
└── Dockerfile
```

Dockerfile：

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html/
```

构建：

```bash
docker build -t my-web:1.0 .
```

启动：

```bash
docker run -d \
  --name my-web \
  -p 127.0.0.1:8081:80 \
  my-web:1.0
```

在宿主机访问：

```text
http://127.0.0.1:8081
```

Nginx 就会提供网站文件。

### 9.2 Hugo 博客的情况

Hugo 是静态站点生成器。

它的一般发布过程是：

```text
Markdown 文章
     │
     ▼
    Hugo
     │
     ▼
  HTML/CSS/JS
     │
     ▼
   public/
     │
     ▼
  Nginx 镜像
     │
     ▼
   网站容器
```

先在 Hugo 项目中执行：

```bash
hugo --minify
```

然后通过 Dockerfile 将生成的 `public` 目录复制到 Nginx 镜像：

```dockerfile
FROM nginx:alpine

COPY public/ /usr/share/nginx/html/
```

这种方式可以将已生成的网站作为静态内容部署，而不必在最终运行容器里启动 Hugo 开发服务器。

当然，网站中如果依赖后端 API，还需要单独部署对应的后端服务。

---

## 十、部署到自己的 Ubuntu 服务器

当项目本地测试成功后，可以将代码和配置提交到 Git 仓库。

随后在服务器上：

```bash
git clone <项目仓库地址>
cd <项目目录>
```

构建并启动：

```bash
docker compose up -d --build
```

查看状态：

```bash
docker compose ps
```

检查接口：

```bash
curl http://127.0.0.1:8000/health
```

如果项目只绑定了宿主机的 `127.0.0.1`，外部电脑无法直接访问这个端口。

可以通过 SSH 端口转发进行测试：

```bash
ssh -L 8000:127.0.0.1:8000 用户名@服务器地址
```

建立连接后，在本地浏览器访问：

```text
http://127.0.0.1:8000/docs
```

就可以访问服务器上的 FastAPI。

如果需要正式对外提供服务，可以在前面配置 Nginx、Caddy 等反向代理，并结合域名、HTTPS、访问控制和防火墙策略进行部署。

---

## 十一、常见问题和排查思路

| 问题 | 首先检查什么 |
|---|---|
| 容器启动后立即退出 | `docker ps -a` 和 `docker logs` |
| 端口被占用 | `ss -lntp`、`docker ps` |
| 修改代码后没有生效 | 是否重新构建镜像并创建容器 |
| 数据在重建后消失 | 数据是否保存在正确的持久化卷 |
| 容器里无法访问 API | 应用是否监听 `0.0.0.0` |
| 外部无法访问服务 | 宿主机监听地址、端口映射、防火墙 |
| 无法连接 Docker daemon | Docker 服务状态与当前用户权限 |

还需要注意两个安全边界。

第一，Docker 并不是完整的安全沙箱。应用仍然需要做好权限控制、依赖管理和访问限制。

第二，生产环境应当优先使用非 root 用户运行应用、固定受信任的基础镜像和依赖版本，并避免将 Docker Socket 或敏感宿主机目录直接挂载给不可信容器。

对于已有数据的生产环境，应该先备份，再进行升级和清理。

---

## 十二、我的 Docker 命令速查表

| 目标 | 命令 |
|---|---|
| 查看运行中的容器 | `docker ps` |
| 查看全部容器 | `docker ps -a` |
| 查看镜像 | `docker images` |
| 启动容器 | `docker start 名称` |
| 停止容器 | `docker stop 名称` |
| 重启容器 | `docker restart 名称` |
| 删除停止的容器 | `docker rm 名称` |
| 查看日志 | `docker logs -f 名称` |
| 进入容器 | `docker exec -it 名称 sh` |
| 构建镜像 | `docker build -t 名称:标签 .` |
| 查看卷 | `docker volume ls` |
| 查看磁盘占用 | `docker system df` |
| Compose 启动 | `docker compose up -d` |
| Compose 重新构建并启动 | `docker compose up -d --build` |
| Compose 查看日志 | `docker compose logs -f` |
| Compose 停止并删除容器 | `docker compose down` |
| Compose 查看最终配置 | `docker compose config` |

这些命令不需要一次全部背下来。

实际使用时，优先掌握五类操作：查看、启动、停止、构建、排错。

涉及删除镜像、卷以及系统清理的命令，应当确认资源用途后再执行。

---

## 十三、学习总结：Docker 真正解决了什么？

这次学习后，我对 Docker 的理解不再是“把服务装进一个盒子”。

更准确地说：

**Docker 将应用的构建环境、运行依赖和启动方式转化成可复用的镜像，再通过容器运行。**

我可以把整个过程收敛为一条主线：

```text
代码
 │
 ▼
Dockerfile
 │
 ▼
docker build
 │
 ▼
镜像 Image
 │
 ▼
docker run / compose up
 │
 ▼
容器 Container
 │
 ├── 应用进程
 ├── 网络端口
 └── 持久化数据 Volume
```

其中有几个关键判断：

**镜像负责交付，容器负责运行，Volume 负责持久化，Compose 负责组织服务。**

Dockerfile 解决“应用需要什么环境，如何构建”。

Docker Compose 解决“服务应该如何运行，需要什么网络、端口和存储”。

这也解释了为什么实际部署时，既需要 Dockerfile，也经常需要 Compose。

对于我自己的项目，接下来就可以按照这条路线实践：

```text
FastAPI / Python 项目
      ↓
编写 Dockerfile
      ↓
构建镜像
      ↓
编写 Compose 配置
      ↓
运行和测试
      ↓
持久化数据
      ↓
部署到 Ubuntu
      ↓
更新、观察与排错
```

以后再看到一个陌生的 Docker 项目，我可以先检查 Dockerfile、Compose 配置、镜像入口命令、端口和卷，而不是直接复制一段命令执行。

这才是从“会使用 Docker”走向“能独立部署自己的应用”的关键。

---

## 参考资料

- Docker 官方入门：https://docs.docker.com/get-started/
- Dockerfile 学习：https://docs.docker.com/learn/content/write-your-first-dockerfile/
- Docker Python 指南：https://docs.docker.com/guides/python/
- Docker Compose 入门：https://docs.docker.com/compose/gettingstarted/
- Docker 数据存储：https://docs.docker.com/engine/storage/
- Ubuntu 安装 Docker：https://docs.docker.com/engine/install/ubuntu/