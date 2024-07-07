### 简单介绍   
config.json是通用的配置数据文件   
[default_config.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/default_config.json) 为避免更新时覆盖掉配置文件 默认的配置文件   

### 字段说明   
{
"type": "v4", //IP类型该字段已废弃   
"ipv4": "on", //是否开启IPV4更新，"on"为开启 "off"为关闭 ，开启后更新A记录    
"ipv6": "on" , //是否开启IPV6更新，"on"为开启 "off"为关闭  ，开启后更新AAAA记录    
"dns_server": 1, //DNS服务商 1为腾讯云dnspod 2为阿里云 3为华为云    
"cdn_server": 1, //CDN服务商 1为CloudFlare、2为CloudFront、3为Gcore  
"affect_num": 2, //单线路解析IP数量，DNSPOD免费版只支持单线路2个IP，华为阿里可以设置5个   
"region_hw": "cn-east-3", //华为云地域，国际版账号需要改为海外地域标识   
"region_ali": "cn-hongkong", //阿里云地域，国际版账号需要改为海外地域标识   
"ttl": 600, //ttl 建议改为您所用dns支持的最低ttl   
"secretid": "AKIDV**********Hfo8CzfjgN",   //对接API的 secretid    
"secretkey": "ZrVs*************gqjOp1zVl", //对接API的 secretkey    
"key": "o1zrmHAF",   //优选数据服务商提供的KEY     
"data_server": 1, //优选数据服务商 1为monitor.gacjie.cn 2为stock.hostmonit.com 3为345673.xyz    
"integral": 99999999 //优选数据服务商提供的KEY对应的积分   
}    
