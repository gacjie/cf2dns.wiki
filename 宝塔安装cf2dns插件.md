##### 简单介绍
{alert type="info"}
为了方便部署，因此将原项目github.com/ddgth/cf2dns做成了宝塔插件。
功能上主要用于将CloudFlare CloudFront Gcore优选IP地址解析到您的域名记录中。
{/alert}
##### 准备事项
{alert type="info"}
使用本教程前请先查看文章 [CloudFlare SAAS(cname) 接入网站域名](/post-413.html) 使用SAAS功能接入后再查看本教程操作。
{/alert}
{callout color="#ff0000"}
 **域名** 
{/callout}
{card-describe title="描述"}
请将您的域名ns服务商修改更换为，腾讯云、阿里云、华为云国内版。
可以使用非网站域名使用cname方式，提供服务。
{/card-describe}
{callout color="#ff0000"}
 **宝塔Linux面板** 
{/callout}
{card-describe title="描述"}
需要一台安装了宝塔Linux面板的服务器用来安装插件。
{/card-describe}

##### 下载插件
https://github.com/gacjie/cf2dns/releases/latest

##### 注意事项
{alert type="info"}
插件安装时请关闭宝塔系统加固插件，会终止安装脚本的执行。
插件只会更新电信、移动、联通三网线路的IP，因此还需要将回退源设置到默认线路上。
使用插件前请确保您的网站域名使用cname或saas方式接入，并且域名解析在dnspod、华为云、阿里云。
{/alert}
##### 安装插件
![cf2dnsinstall.png](https://www.baota.me/usr/uploads/2024/03/1665838300.png)

##### 配置DNS接口信息
![QQ截图20240315182825.png](https://www.baota.me/usr/uploads/2024/03/349052635.png)
{card-describe title="描述"}
IPV6&IPV4：同时开启IPV6&IPV4支持将会请求2次接口消耗双倍积分。
腾讯云密钥获取 https://console.cloud.tencent.com/cam/capi
阿里云密钥获取 https://help.aliyun.com/document_detail/53045.html?spm=a2c4g.11186623.2.11.2c6a2fbdh13O53 注意需要添加DNS控制权限 AliyunDNSFullAccess
华为云后台获取 https://support.huaweicloud.com/devg-apisign/api-sign-provide-aksk.html
解析数量：这个是每个线路解析的IP，更移动联通电信三条线路。DNSPOD免费版只支持单线路2个IP，华为阿里可以设置5个