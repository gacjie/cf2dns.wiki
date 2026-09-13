### 简单介绍

cf2dns 基于 Python 3，对第三方包**零依赖**（V1.15 起去 SDK 化，`requirements.txt` 为空）。  
统一入口为 `cf2dns.py`（旧名 `cf2dns_global.py` 已合并进该文件）。

使用本教程前请先查看 [CloudFlare SAAS(cname) 接入网站域名](https://www.baota.me/post-413.html)。

### 准备事项

- 任意带 Python 3.7+ 的 Linux（下列以 Debian / Ubuntu 为例）
- 域名 NS 在 DNSPod / 阿里云 / 华为云 / 青云，并已接入 CDN

### 安装

```bash
# 确认 Python 3
python3 --version

# 更新索引并安装 git（按需）
apt-get -y update
apt-get install -y git

# 拉取代码
git clone https://github.com/gacjie/cf2dns.git
cd cf2dns
```

可选：用 venv 隔离环境（**不是必须**，因为没有第三方依赖）：

```bash
apt-get install -y python3-venv
python3 -m venv .venv
source .venv/bin/activate
# 若仍执行 pip install -r requirements.txt，当前等价于空操作，可跳过
```

### 准备配置

配置文件在 `config/` 目录（V1.15 起）。首次可用默认模板：

```bash
cp config/default_config.json config/config.json
# 不要直接用 default_domains.json —— 里面是上游作者的示例域名
echo '{}' > config/domains.json
```

然后编辑：

- [config 配置文件说明](config配置文件说明) → `nano config/config.json`
- [domains 配置文件说明](domains配置文件说明) → `nano config/domains.json`

宝塔 / Docker 生成的同名备份可直接拷进 `config/` 使用。

### 手动跑一次

```bash
python3 cf2dns.py
```

日志默认写在项目根目录 `cf2dns.log`。看到各线路 `CHANGE DNS SUCCESS` 即表示本轮成功（仍建议到云厂商控制台核对记录）。

若要用环境变量喂配置（日志打 stdout 且脱敏）：

```bash
export CONFIG='{"ipv4":"on",...}'
export DOMAINS='{"example.com":{"@":["CM","CU","CT"]}}'
python3 cf2dns.py --env
```

### 添加计划任务

```bash
crontab -e
```

每 15 分钟执行一次（路径按实际安装位置修改；若用了 venv，把 python3 换成 venv 里的解释器）：

```
*/15 * * * * /usr/bin/python3 /root/cf2dns/cf2dns.py
```

频率建议 **≥ 15 分钟**。脚本启动后会有一段随机延时，避免所有用户同时打优选接口。

### 与旧版教程的差异

| 旧写法 | 现写法 |
| --- | --- |
| `pip install -r requirements.txt`（装云厂商 SDK） | 可跳过，零依赖 |
| `mv default_*.json` 到项目根 | 放到 `config/config.json`、`config/domains.json` |
| `python cf2dns_global.py` | `python3 cf2dns.py` |
