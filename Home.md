# cf2dns Wiki

从第三方「优选 IP」接口拉取 CDN 节点，按移动 / 联通 / 电信三网线路写入域名解析。

当前版本 **V1.15**。三个入口脚本已合并为 `cf2dns.py` 一个；核心逻辑在 `module/core.py`。

## 部署方式（四选一）

| 方式 | 说明 |
| --- | --- |
| [宝塔安装 cf2dns 插件](宝塔安装cf2dns插件) | 可视化界面，适合已装宝塔 / aaPanel 的机器 |
| [Docker 部署](Docker部署运行cf2dns) | 容器常驻或单次执行，挂载配置目录或环境变量均可 |
| [python3 独立部署](python3部署运行cf2dns_global) | 任意 Linux，零第三方依赖，配 crontab 即可 |
| [GitHub Actions](GitHub-Actions-运行cf2dns_actions) | 无需自备服务器，用仓库 Secrets 喂配置 |

> 统一入口命令：  
> 宝塔：`btpython /www/server/panel/plugin/cf2dns/cf2dns.py`  
> 独立 / Docker 文件形态：`python3 cf2dns.py`  
> Actions / 环境变量形态：`python cf2dns.py --env`

## 配置说明

- [config 配置文件说明](config配置文件说明) — `config/config.json`
- [domains 配置文件说明](domains配置文件说明) — `config/domains.json`
- [WeTest 付费服务说明](WeTest付费服务说明)

备份迁移时只需要上述两个 JSON；宝塔、python3、Docker、Actions 通用。V1.15 起文件在 `config/` 目录（旧版根目录备份仍可直接放进 `config/`）。

## 能力一览

- **CDN**：CloudFlare、CloudFront、EdgeOne、Gcore（IPv4 / IPv6）
- **解析商**：DNSPod、AliDNS、华为云 DNS、青云 DNS（V1.15）
- **依赖**：纯 Python 3 标准库，无第三方包（V1.15 起去 SDK 化）
- **部署**：宝塔插件 / Docker（V1.15）/ python3 独立 / GitHub Actions，四种共用同一份 `config/` 数据

## 使用前注意

1. 网站域名需用 CNAME / SAAS 接入 CDN，解析落在上述国内支持三网线路的 DNS 商。
2. 脚本只更新电信 / 移动 / 联通线路；请把回退源设在默认线路上。
3. 执行频率建议 **≥ 15 分钟**（优选接口按此节奏更新，更勤只会白耗积分）。
4. 宝塔安装时请先关闭「系统加固」类插件，否则会打断安装脚本。
