### 简单介绍

`config/domains.json` 是通用域名配置（宝塔、python3、Docker、Actions 共用）。  
模板参考 [config/default_domains.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/default_domains.json) —— **新装请勿照抄里面的域名**（那是上游作者示例：`gacjie.cn` / `baota.me`），应改成自己的。

V1.15 起路径为 `config/domains.json`。Docker 首次启动会生成空对象 `{}`，不会自动填入示例域名。

Actions 形态把整份 JSON 放进 Secret 名 `DOMAINS` 即可。

### 字段说明

结构：`{ "域名": { "主机名": ["线路码", ...] } }`  
空主机名（根域名）用 `"@"`。

```json
{
  "example.com": {
    "@": ["CM", "CU", "CT"],
    "www": ["CM", "CU", "CT"],
    "api": ["CM", "CU", "CT"]
  },
  "another.example.net": {
    "@": ["CM", "CU", "CT"]
  }
}
```

### 线路码

| 码 | 含义 | 说明 |
| --- | --- | --- |
| `CM` | 移动 | 默认线路，UI 可用 |
| `CU` | 联通 | 默认线路，UI 可用 |
| `CT` | 电信 | 默认线路，UI 可用 |
| `AB` | 境外 | 引擎支持；优选接口只返回三网，AB/DEF 复用 CT 数据。界面默认未开放，需手改本文件 |
| `DEF` | 默认 | 同上 |

定义见仓库 [config/lines.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/config/lines.json)。

### 注意

1. 域名必须已在所用 DNS 服务商中添加，且已用 CNAME / SAAS 接入 CDN。
2. 脚本只维护你在本文件里列出的主机名与线路；其它记录不会动。
3. 回退源请单独解析到默认线路，不要只依赖三网优选记录。
