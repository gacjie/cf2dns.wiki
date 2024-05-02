### 简单介绍   
domains.json是通用的域名数据配置文件   
[default_domains.json](https://raw.githubusercontent.com/gacjie/cf2dns/main/default_domains.json) 为避免更新时覆盖掉配置文件 默认的域名配置   

### 字段说明   
{
    "gacjie.cn": {//域名     
        "@": ["CM", "CU", "CT"],  //主机名：线路[CM=移动 CU=联通 CT=电信]    
        "www": ["CM", "CU", "CT"],     
        "tools": ["CM", "CU", "CT"],     
        "monitor": ["CM", "CU", "CT"]     
    },      
    "baota.me": {    
        "@": ["CM", "CU", "CT"],     
        "www": ["CM", "CU", "CT"]    
    }    
        
}     
