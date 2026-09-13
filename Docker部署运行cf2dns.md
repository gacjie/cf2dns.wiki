### 简单介绍

Docker 是第四种部署方式，**不引入新的运行形态**：容器里跑的仍是同一个 `cf2dns.py`。

- 挂载 `./config` → 文件形态（与宝塔 / 独立部署同一套 JSON）
- 设置 `CONFIG` + `DOMAINS` 环境变量 → 环境变量形态（日志自动脱敏）

定时由 `docker/entrypoint.sh` 循环负责（不用 cron），默认每 900 秒跑一轮。

使用前请先完成 [CloudFlare SAAS(cname) 接入网站域名](https://www.baota.me/post-413.html)。

### 准备事项

- 已安装 Docker 与 Docker Compose（v2：`docker compose`）
- 域名 NS 在 DNSPod / 阿里云 / 华为云 / 青云，并已接入 CDN

暂不提供预构建镜像，请在仓库根目录自行 `build`。

### 方式 A：挂载配置目录（推荐）

目录结构与宝塔插件版一致，旧备份可直接拷进 `config/`。

```bash
git clone https://github.com/gacjie/cf2dns.git
cd cf2dns
docker compose up -d --build
```

首次启动会自动生成：

- `config/config.json`（来自模板）
- `config/domains.json`（空对象 `{}`，**不会**塞入上游作者域名）
- 以及 `data_provider.json` 等随包清单（已存在的文件不会被覆盖）

编辑配置后重启容器即可：

```bash
# 按说明改好密钥、域名
# 详见 wiki：config配置文件说明、domains配置文件说明
nano config/config.json
nano config/domains.json

docker compose restart
docker compose logs -f
```

常用命令：

```bash
docker compose up -d      # 后台常驻
docker compose logs -f    # 看日志
docker compose down       # 停止并移除容器
```

### 方式 B：环境变量喂配置

适合 Portainer、Kubernetes Secret 等不方便管文件的场景。日志走 stdout 且自动脱敏。

在 `docker-compose.yml` 里：

1. **注释掉** `volumes` 整段
2. **取消注释** `CONFIG` / `DOMAINS`（需要自定义优选源时再加 `PROVIDER`）

示例（值请改成自己的）：

```yaml
environment:
  TZ: Asia/Shanghai
  RUN_INTERVAL: 900
  CONFIG: '{"ipv4":"on","ipv6":"off","dns_server":1,"affect_num":2,"ttl":600,"secretid":"你的","secretkey":"你的","key":"o1zrmHAF","data_server":1}'
  DOMAINS: '{"example.com":{"@":["CM","CU","CT"],"www":["CM","CU","CT"]}}'
  # PROVIDER 仅自定义优选源时需要；不设则用镜像内 data_provider.json
```

然后：

```bash
docker compose up -d --build
docker compose logs -f
```

### 环境变量说明

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| `RUN_INTERVAL` | `900` | 两轮之间等待秒数。优选接口约 15 分钟一批，设更短只是白耗积分。设 `0` 表示跑一次就退出 |
| `RUN_TIMEOUT` | `600` | 单轮兜底超时（秒），正常远达不到 |
| `TZ` | `Asia/Shanghai` | 日志时间戳时区（镜像已装 tzdata） |
| `CF2DNS_ARGS` | 空 | 透传给 `cf2dns.py`。填 `--env` 可在方式 A 下强制脱敏 |
| `CF2DNS_LOG_FILE` | 空 | 设为 `/app/config/cf2dns.log` 可把文件日志落到挂载目录；不设则只写容器内 `/app/cf2dns.log`（重建即丢）。stdout 始终有一份，`docker logs` 能看到 |
| `CONFIG` / `DOMAINS` / `PROVIDER` | — | 方式 B 使用；`PROVIDER` 可选 |

### 只跑一次

配合外部调度（宿主机 cron、k8s CronJob）时：

```bash
# compose 临时覆盖间隔
RUN_INTERVAL=0 docker compose run --rm cf2dns

# 或直接 docker run（需自行挂载或传入环境变量）
docker build -t cf2dns .
docker run --rm -e RUN_INTERVAL=0 -v "$PWD/config:/app/config" cf2dns
```

### 健康检查

常驻模式（`RUN_INTERVAL` ≠ 0）下，entrypoint 每轮结束后会 touch 心跳文件。超过约「两个间隔 + 缓冲」无更新时，`docker ps` 的 STATUS 会显示 unhealthy，用于发现「容器还活着但已不再轮转」的情况。单次模式（`RUN_INTERVAL=0`）不做健康判定。

### 注意事项

1. **不要把带密钥的 `config/config.json` / `config/domains.json` 打进镜像**。Dockerfile 是逐文件 COPY，且 `.dockerignore` 已排除这两份用户数据。
2. 挂载 `./config` 会遮住镜像内的 `config/`，所以随包 JSON 放在镜像的 `defaults/`，由 entrypoint 启动时补齐到挂载目录。
3. 单轮失败（例如配置还没填好）**不会**让容器退出，改完挂载目录里的配置后等下一轮即可。
4. 容器默认以 **root** 运行。这是为了挂载目录常常属 root（docker 代建的、或本来就用 root 操作）时也能写进配置模板。想收紧权限，在 `docker-compose.yml` 里取消注释 `user: "1000:1000"`，并先把宿主机的 `config` 目录 `chown` 成同一个 uid；否则 entrypoint 会跳过补齐并在日志里记一条。
5. `docker stop` / `docker compose down` 会在**当前这一轮跑完后立即退出**，不会白等满 10 秒宽限期，也不会在停止时反而新起一轮解析更新。
6. 镜像未在所有平台实机验证过（arm64 的 NAS、旧版 busybox 等）。若 `docker compose logs` 里看到 `timeout` 相关报错，多半是 busybox 版本较老、`timeout` 要求 `-t SECS` 写法，可在 `docker/entrypoint.sh` 里调整。
