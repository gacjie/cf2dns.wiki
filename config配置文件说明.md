### 简单介绍

`config/config.json` 是通用配置（宝塔、python3、Docker、Actions 共用）。  
模板文件为 [config/default_config.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/default_config.json)。

V1.15 起路径为 `config/config.json`（旧版在插件根目录的 `config.json` 仍可直接拷进 `config/`）。  
发布包 / Docker 镜像**不会**带上用户自己的 `config.json`，避免覆盖或泄露密钥。

Actions 形态把整份 JSON 放进 Secret 名 `CONFIG` 即可，字段相同。

### 字段说明

```json
{
  "type": "v4",
  "ipv4": "on",
  "ipv6": "off",
  "dns_server": 1,
  "cdn_server": 1,
  "affect_num": 2,
  "region_hw": "cn-east-3",
  "region_ali": "cn-hongkong",
  "ttl": 600,
  "secretid": "AKIDV**********Hfo8CzfjgN",
  "secretkey": "ZrVs*************gqjOp1zVl",
  "key": "o1zrmHAF",
  "data_server": 1,
  "integral": 99999999
}
```

| 字段 | 说明 |
| --- | --- |
| `type` | 已废弃，可忽略 |
| `ipv4` | `"on"` / `"off"`，开启则更新 A 记录 |
| `ipv6` | `"on"` / `"off"`，开启则更新 AAAA 记录；与 IPv4 同时开会请求两次接口、双倍积分 |
| `dns_server` | 解析商：`1` DNSPod，`2` AliDNS，`3` 华为云，`4` 青云（V1.15） |
| `cdn_server` | 已废弃，可忽略 |
| `affect_num` | 每条线路写入的 IP 个数。DNSPod 免费版单线路通常最多 2；阿里 / 华为可更高 |
| `region_hw` | 仅华为云生效的地域代码；国际版账号改为对应海外地域 |
| `region_ali` | 仅阿里云生效的地域代码；国际版账号改为对应海外地域 |
| `ttl` | TTL，建议设为所用 DNS 支持的最低值 |
| `secretid` / `secretkey` | 云厂商 API 密钥（随 `dns_server` 含义对应各家 AK/SK） |
| `key` | 优选数据接口授权码，默认免费码 `o1zrmHAF` |
| `data_server` | 优选源 id，对应 [config/data_provider.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/data_provider.json) 里的 `id`（界面只展示未 `disabled` 的项） |
| `integral` | 积分余额缓存；界面「更新积分」会刷新，引擎运行不依赖此字段写对 |

青云（`dns_server: 4`）无地区参数，`region_hw` / `region_ali` 可保留默认值不改。

### 自定义优选源

- **文件形态**：直接改 `config/data_provider.json`（或宝塔「数据服务」相关配置所依赖的同一文件）。
- **Actions / Docker 环境变量形态**：可选设置 Secret / 环境变量 `PROVIDER`（整份 JSON 数组）。配了就整份覆盖，不与预置清单合并；不配则回退读 `config/data_provider.json`。

环境变量名故意仍叫 `PROVIDER`，与文件名 `data_provider.json` 不一致，以免打断已有仓库 Secret。
