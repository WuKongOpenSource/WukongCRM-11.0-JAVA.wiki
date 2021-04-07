1、去seata官网下载1.2.0版本seata  [链接在此](http://seata.io/en-us/blog/download.html)<br/>
2、将文件下载到服务器或本地，修改 seata/conf/registry.conf文件<br/>
   将type改为nacos,修改nacos相关配置信息
3、初始化seata数据库，默认需要初始化到wk_crm_single数据库的同级数据库