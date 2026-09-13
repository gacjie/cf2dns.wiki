### 简单介绍

为方便部署，本项目提供宝塔 / aaPanel 插件版（可视化配置）。  
功能：把 CloudFlare / CloudFront / EdgeOne / Gcore 等优选 IP 按三网线路写入域名解析。

插件**不会**自己定时跑，需要你在宝塔「计划任务」里手动加一条 Shell 任务。

### 准备事项

使用前请先阅读 [CloudFlare SAAS(cname) 接入网站域名](https://www.baota.me/post-413.html)。

**域名**

请将域名 NS 更换为腾讯云 DNSPod、阿里云、华为云或青云（需支持国内三网分线路）。也可用非网站域名以 CNAME 方式提供服务。

**面板**

需要一台已安装宝塔 Linux 面板或 aaPanel 的服务器。已测版本见仓库 README（含 aapanel 7、btpanel 7 / 9 / 10 等）。

### 下载插件

https://github.com/gacjie/cf2dns/releases/latest

### 注意事项

1. 安装时请关闭宝塔「系统加固」类插件，否则会终止安装脚本。
2. 脚本只更新电信 / 移动 / 联通线路 IP，请把回退源设在默认线路上。
3. 域名需已用 CNAME / SAAS 接入 CDN，且解析在上述 DNS 商。
4. 青云解析为 V1.15 新增：界面可选，无需填地区；建议用后到青云控制台核对记录。
5. V1.15 起用户数据在 `config/config.json` 与 `config/domains.json`；升级会自动从旧根目录迁移。

### 安装插件

![install_plugin.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/install_plugin.png)

### 配置 DNS 接口信息

界面在「解析配置」页（框架 + 子页面结构，V1.15 起）。

![QQ截图20240315182825.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/set_dns_api.png)

- **IPv4 / IPv6**：同时开启会请求两次优选接口，消耗双倍积分。
- **DNS 服务商**：DNSPod / AliDNS / 华为云 / 青云（青云无地区参数）。
- **密钥获取**
  - 腾讯云：https://console.cloud.tencent.com/cam/capi
  - 阿里云：https://help.aliyun.com/document_detail/53045.html （需 `AliyunDNSFullAccess`）
  - 华为云：https://support.huaweicloud.com/devg-apisign/api-sign-provide-aksk.html
  - 青云：https://console.qingcloud.com/access_keys/
- **解析数量**：每条线路写入的 IP 个数。DNSPod 免费版单线路通常最多 2 个；阿里 / 华为可设更高（常见到 5）。

### 国际版 / 地区

V1.5 起阿里云、华为云可选手动地区；青云、DNSPod 无地区字段。

![region.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/International.png)

国际版账号把地域改成账号所在区域即可。参考：

- 华为云 Endpoint：https://developer.huaweicloud.com/endpoint?DNS
- 阿里云 Region：https://help.aliyun.com/document_detail/2355662.html

### 网站域名

![domane.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/domain.png)

默认示例域名请删除。域名必须已在所用 NS 服务商中添加。界面默认线路为移动 / 联通 / 电信；境外（AB）、默认（DEF）需手改 `config/domains.json`（引擎支持，UI 默认未开放）。

### 配置 IP 数据服务商

![datas.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/set_data_api.png)

下拉项由 `config/data_provider.json` 生成（带 `"disabled": true` 的源不会出现在界面）。当前常见可选项包括：

- CloudFlare 官方优选（WeTest.vip / HostMonit.com / Smognode1.top）
- CloudFront 官方优选（WeTest.vip）
- EdgeOne 官方优选（WeTest.vip）

**KEY**：优选接口授权码，默认 `o1zrmHAF` 可永久免费使用。  
**积分**：保存时按当前填写的 KEY 向接口查询余额。

### 设置计划任务

![crontab.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/crontab.png)
![updata.png](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/image/updata.png)

插件不会自动创建计划任务。配置好解析、数据服务与域名后，在宝塔添加 Shell 任务：

```text
btpython /www/server/panel/plugin/cf2dns/cf2dns.py
```

（「计划任务」页也会显示上述路径。）执行周期建议 **≥ 15 分钟**。加好后先手动执行一次，查看插件目录下 `cf2dns.log` 是否正常。

### 数据备份

只需备份：

- `config/config.json` — 配置
- `config/domains.json` — 域名

可与 python3 / Docker / Actions 互相迁移。
