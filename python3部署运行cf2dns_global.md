### 简单介绍   
cf2dns基于python3编写的脚本。   
理论上支持任何python3运行环境。   
使用本教程前请先查看文章 [CloudFlare SAAS(cname) 接入网站域名](https://www.baota.me/post-413.html) 使用SAAS功能接入后再查看本教程操作。   

### 准备事项    
由于debian11 系统自带python3.9。   
本教程在debian11部署项目代码。   
其他操作系统请参考。   
   
### 查看系统自带python3版本号是否为python3   
python3 --version   
    
### 更新系统 以避免后续执行报错   
apt-get -y update    
   
### 安装GIT   
apt-get install -y git    
   
### 下载项目代码    
git clone https://github.com/gacjie/cf2dns.git   
    
### 进入cf2dns代码目录   
cd cf2dns   
   
### 安装python3-venv 虚拟环境   
apt-get install -y python3-venv   
    
### 创建名为cf2dns的python3虚拟运行环境   
python3 -m venv cf2dns   
    
### 激活虚拟环境   
source cf2dns/bin/activate   
    
### 虚拟环境中安装pip   
python -m ensurepip   
    
### 确认pip安装成功   
pip --version   
   
### 安装cf2dns所需软件包   
pip install -r requirements.txt    
   
### 重命名默认配置文件    
mv default_config.json config.json    
mv default_domains.json domains.json   
    
### 编辑修改配置    
config domains配置文件通用，可直接上传插件部署配置生成的文件。    
[config配置文件说明.md](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/config配置文件说明.md)     
nano config.json      
[domains配置文件说明.md](https://raw.githubusercontent.com/wiki/gacjie/cf2dns/config配置文件说明.md)    
nano domains.json   
   
### 运行脚本测试是否正常     
python cf2dns_global.py    
    
### 添加计划任务    
crontab -e    
    
*/15 * * * * /root/cf2dns/cf2dns/bin/python3 /root/cf2dns/cf2dns_global.py    

