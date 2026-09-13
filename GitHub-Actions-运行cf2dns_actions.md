### 简单介绍

GitHub Actions 适合没有长期在线机器、或不想维护运行环境的场景。  
入口命令为 `python cf2dns.py --env`（旧入口 `cf2dns_actions.py` 已合并）。

使用前请先完成 [CloudFlare SAAS(cname) 接入网站域名](https://www.baota.me/post-413.html)。

### 获取 SecretId、SecretKey

- 腾讯云：https://console.cloud.tencent.com/cam/capi
- 阿里云：https://help.aliyun.com/document_detail/53045.html （需 `AliyunDNSFullAccess`）
- 华为云：https://support.huaweicloud.com/devg-apisign/api-sign-provide-aksk.html
- 青云：https://console.qingcloud.com/access_keys/

### 隐私说明（重要）

Fork 后的公开仓库无法改成私有，任何人都能打开 Actions 日志。

当前版本已做两层防护：

1. 运行时用 `RedactingLogger` 把密钥、授权码、域名 / 子域名替换成 `***`
2. 在真实 GitHub Actions 环境会发 `::add-mask::`，让后续输出（含 traceback、厂商原文）也被平台屏蔽

仍建议：不要把未脱敏的调试 `print` 加回代码；自定义 Secret 字段名若扩展了配置，需同步进源码里的 `SECRET_FIELDS`。

### Fork 项目

![fork.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/fork.png)

### 配置 Repository secrets

进入 Fork 后的仓库：Settings → Secrets and variables → Actions。

![actions.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/actions.png)

| Secret | 是否必需 | 内容 |
| --- | --- | --- |
| `CONFIG` | 必需 | 等同于 [config/default_config.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/default_config.json)，整份 JSON 字符串。字段见 [config 配置文件说明](config配置文件说明) |
| `DOMAINS` | 必需 | 域名映射 JSON。字段见 [domains 配置文件说明](domains配置文件说明)。不要直接抄仓库里的 `default_domains.json`（那是作者示例域名） |
| `PROVIDER` | 可选 | 自定义优选源清单。**不配则自动读仓库内** [config/data_provider.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/data_provider.json)。名字仍叫 `PROVIDER`，与文件名不一致是有意为之，兼容旧仓库 Secret |

示例形状（请换成自己的值，Actions 里填一整行 JSON 即可）：

```json
{"ipv4":"on","ipv6":"off","dns_server":1,"affect_num":2,"ttl":600,"secretid":"...","secretkey":"...","key":"o1zrmHAF","data_server":1}
```

```json
{"example.com":{"@":["CM","CU","CT"],"www":["CM","CU","CT"]}}
```

### 定时与手动触发

仓库已带 [.github/workflows/run.yml](https://raw.githubusercontent.com/gacjie/cf2dns/main/.github/workflows/run.yml)：

- `push` 到 `main` 会跑一次
- cron 默认约每 16 分钟（`*/16 * * * *`），可按需改长，不建议低于 15 分钟

![workflows.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/workflows.png)

提交后到 Actions → build 查看日志。出现 `CHANGE DNS SUCCESS` 表示本轮写解析成功；同时观察后续定时是否稳定触发（GitHub Actions 偶发延迟属正常）。

![all.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/all.png)
![build.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/build.png)

### 与旧版教程的差异

| 旧写法 | 现写法 |
| --- | --- |
| 必须配置 `PROVIDER` | 可选；不配读仓库 `config/data_provider.json` |
| 链接指向根目录 `default_config.json` / `provider.json` | 文件在 `config/`，优选清单名为 `data_provider.json` |
| `cf2dns_actions.py` | `python cf2dns.py --env` |
| 日志明文域名 | 已脱敏为 `***` |
