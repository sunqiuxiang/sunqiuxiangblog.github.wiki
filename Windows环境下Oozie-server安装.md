Welcome to the sunqiuxiangblog.github wiki!
# 1、安装前准备
  Hadoop-2.6.3、spark-2.1.1-bin-hadoop2.6、scala-2.12.1、apache-maven-3.3.9、Git bash、mysql、Oozie4.3.0、ext-2.2(这个官网不好下，可以从csdn下载)
### hadoop、spark、scala的安装在这里就不赘述了，网上资料很多，本文主要针对oozie安装。
# 2、开始安装
  ### (1)我是从官网下载的未编译的Oozie源码，解压后的结构如下
  ![](https://github.com/sunqiuxiang/image/blob/master/1.png)
  ### (2)安装maven并配置maven_home 在path中添加%maven_home%\bin
  ### (3)修改pom.xml
    以下是我修改的pom中的部分版本
   ![](https://github.com/sunqiuxiang/image/blob/master/tag1.png)

   运行编译命令$mvn clean package assembly:single -DskipTests
![](https://github.com/sunqiuxiang/image/blob/master/TIM%E5%9B%BE%E7%89%8720171110224542.png)
编译好的安装包路径： /oozie-4.3.0/distro/target/oozie-4.3.0-distro.tar.gz
 ![](https://github.com/sunqiuxiang/image/blob/master/3.png)
  ### (4)解压至c:/oozie
       在oozie/oozie-4.3.0目录下创建文件夹libext，将下载好的ext-2.2.zip放在目录下
     ![](https://github.com/sunqiuxiang/image/blob/master/4.png)
       并将hadoop的支持包copy至libext  cp ${HADOOP_HOME}/share/hadoop/*/*.jar libext/
                                      cp ${HADOOP_HOME}/share/hadoop/*/lib/*.jar libext/
！！为了避免tomcat版本冲突问题，需要将jasper-compiler-5.5.23.jar
                                   jasper-runtime-5.5.23.jar
                                   jsp-api-2.1.jar
                                   hsqldb-2.0.0.jar删除
  ### (5)修改oozie-4.3.0/conf/oozie-site.xml
 ![](https://github.com/sunqiuxiang/image/blob/master/tag2.png)
 
 将对应的数据库用户名、密码以及ip修改成你的
  hdppath 是你的hadoop路径

 ### (6)打包
    bin/oozie-setup.sh prepare-war
    当出现New Oozie WAR file with added 'ExtJS library, JARs' at /opt/.version/oozie-4.1.0/oozie-server/webapps/oozie.war
         INFO: Oozie is ready to be started
    说明打包成功！
 ### (7)配置hadoop的core-site.xml
  ![](https://github.com/sunqiuxiang/image/blob/master/tag3.png)
  ### (8)修改C:\oozie\oozie-4.3.0\bin\oozie-setup.ps1
     找到ExtraLibs并修改为你的libext路径   我的是$ExtraLibs = Resolve-Path "C:\oozie\oozie-4.3.0\libext"
  ### (9)启动oozie server
   $ bin/oozied.cmd start
  ### (10)测试
  在浏览器中输入http://localhost:11000/
  ![](https://github.com/sunqiuxiang/image/blob/master/5.png)
  ## 下图是我这个安装过程中所配置的环境变量
  ![](https://github.com/sunqiuxiang/image/blob/master/TIM%E5%9B%BE%E7%89%8720171110230725.png)

                                                                                           @Author ：quinns
