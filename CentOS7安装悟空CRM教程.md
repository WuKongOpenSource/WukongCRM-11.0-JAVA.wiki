### 一、环境安装

   **前置条件：准备一台4核16G及以上的服务器或者虚拟机** 
   #### 安装java环境
          yum -y install java-1.8.0-openjdk-devel;
   #### 安装redis环境并设置开机自启
          yum -y install redis;
          chkconfig redis on;
   #### 安装maven环境
      yum -y install maven;
   #### 安装mysql5.7数据库
      yum -y install wget;
      wget -i -c http://dev.mysql.com/get/mysql57-community-release-el7-10.noarch.rpm;
      yum -y install mysql57-community-release-el7-10.noarch.rpm;
      yum -y install mysql-community-server;
      sudo systemctl start mysqld.service;
      sudo systemctl enable mysqld.service;

      #--查看安装的mysql默认密码,如下图所示

      grep "password" /var/log/mysqld.log

      #--进入mysql,修改默认密码 例：mysql -u root -p"GXOO%eiI/7o>"
      mysql - u root -p"此处为上一步的默认密码"

      #--修改mysql密码，如下图所示
      set global validate_password_policy=LOW;
      ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';

      #--退出
      exit

      #--修改mysql配置
      yum -y install vim;
      vim /etc/my.cnf;

      #--输入 i 进入编辑模式，修改sql_mode设置，如下图所示，将下面sql_mode配置复制，到 [mysqld]下使用 shift+insert 粘贴
      sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
      
      #--修改完毕，按esc按键，然后 :wq 保存并退出，重启mysql
      service mysqld restart;
![查询mysql默认密码](https://images.gitee.com/uploads/images/2021/0207/143052_5000d9e4_8065912.jpeg "查询mysql默认密码")
   ![修改mysql默认密码](https://images.gitee.com/uploads/images/2021/0207/143854_76cd7719_8065912.jpeg "修改mysql默认密码")
![修改mysql配置](https://images.gitee.com/uploads/images/2021/0207/144304_d0d350b6_8065912.jpeg "修改mysql配置")

  #### 安装elasticsearch
      #--在opt目录下安装
      cd /opt;

      #--下载elasticsearch6.8.6
      wget https://file.72crm.com/static/elasticsearch-6.8.6.zip;

      #--下载analysis-icu-6.8.6分词器插件
      wget https://file.72crm.com/static/analysis-icu-6.8.6.zip;

      #--下载unzip
      yum -y install unzip

      #--解压刚才下载的elasticsearch
      unzip elasticsearch-6.8.6.zip
      
      #--将分词器插件解压到elasticsearch/plugins目录下
      unzip analysis-icu-6.8.6.zip -d elasticsearch-6.8.6/plugins/analysis-icu-6.8.6;

      #--创建elasticsearch用户
      useradd elasticsearch;

      #--赋予用户目录权限
      chown -R elasticsearch:elasticsearch elasticsearch-6.8.6;

      #--切换至elasticsearch用户
      su elasticsearch

      #--启动
      cd elasticsearch-6.8.6/bin
      ./elasticsearch -d
      #--退出elasticsearch用户
      exit


  #### 下载其他依赖
      
      #--下载nacos
      wget https://file.72crm.com/static/nacos-server-1.2.1.zip;

      #--下载seata
      wget https://file.72crm.com/static/seata-server-1.2.0.zip;

      #--下载sentinel
      wget https://file.72crm.com/static/sentinel-dashboard-1.7.2.jar;

  #### 下载悟空CRM源码

      #--下载git
      yum -y install git;

      #--下载代码
      git clone https://gitee.com/wukongcrm/crm_pro.git;

      #-- 编译
      cd crm_pro;

      #--下载相应依赖，第一次下载会比较慢，请耐心等待
      mvn install;
      mvn clean -Dmaven.test.skip=true package;

      #--将打包后代码复制到一个目录，方便统一管理
      find root/a *.c -exec mv {} root/b \;
