# Welcome to the springcloud-config-refresh wiki!
## 1.项目结构
本项目有五个小模块
1. eureka-server:注册中心
2. config-server:配置中心
3. application-a:服务A
4. application-b:服务B
5. application-c:服务C

![项目结构截图](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15071578760191_.pic.jpg)

## 2.依赖环境/工具
1. rabbitmq服务
2. git仓库
3. 加密jar包(JCE加密) [下载地址](https://www.oracle.com/technetwork/java/javase/downloads/jce-all-download-5170447.html)
4. jdk1.8
5. springboot 1.5.14
6. springcloud Camden.SR7
7. postman
8. idea

## 3.运行效果
1. 依次启动eureka-server,config-server,再启动application-a,application-b,application-c.
2. 访问对应三个服务获取配置情况,依次post请求:http://127.0.0.1:8081/testa/test/getValue, http://127.0.0.1:8081/testb/test/getValue,http://127.0.0.1:8081/testc/test/getValue
3. 修改对应的git配置文件中dev-mysql.properties的配置,刷新指定服务A,请求url: http://localhost:8889/actuator/bus/refresh?destination=application-a, 然后请求步骤2中的三个url,对比前后配置变化情况,只有服务A的配置被刷新了;
4. 再次修改对应的git配置文件中dev-mysql.properties的配置,刷新全部服务配置,请求url: http://localhost:8889/actuator/bus/refresh, 然后请求步骤2中的三个url,对比前后配置变化情况,只有服务A与服务B的配置被刷新了;

### 启动截图1:
![启动截图1](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15101578801539_.pic_hd.jpg)

### 启动截图2:
![启动截图2](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15111578801566_.pic_hd.jpg)

### 配置截图1:
![配置附件1](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15091578801281_.pic_hd.jpg)

### 配置截图2:
![配置附件2](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15151578809782_.pic.jpg)

### 配置截图3:
![配置附件4](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15161578809804_.pic.jpg)

### 获取配置截图1:
![获取配置附件1](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15061578759026_.pic_hd.jpg)

### 获取配置截图2:
![获取配置附件2](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15121578801642_.pic_hd.jpg)

### 获取配置截图3:
![获取配置附件3](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15131578801674_.pic_hd.jpg)

### 配置加密截图:
![配置加密附件](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15051578758983_.pic.jpg)

### 配置解密截图:
![配置加密附件](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15141578801786_.pic.jpg)

### 刷新指定服务配置截图:
![刷新指定服务配置附件](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15041578758818_.pic_hd.jpg)

### 刷新所有服务配置截图:
![刷新所有服务配置附件](https://github.com/gefangyu/springcloud-config-refresh/blob/master/springcloud-config-demo/resources/images/15171578810715_.pic_hd.jpg)

## 4.运行前准备工作
### 安装rabbitmq
  * 安装方式docker,windows,macOS,Linux等都可以,请自行百度,google安装
### 下载安装postman
  * 下载<a href="https://www.getpostman.com/">链接</a>
*   该工具主要用于发送http请求查看相关结果
### 下载加密相关的jar 
   * JCE加密(JDK1.8版本) [下载地址](https://www.oracle.com/technetwork/java/javase/downloads/jce-all-download-5170447.html)
*    该jar主要用于对敏感信息加密与加密,让config-server自行处理.
### git仓库
* 自行安装搭建,或使用github,或使用码云等服务都可以

## 5.各个模块说明
### 父pom.xml
* 统一配置springboot版本依赖
* 统一配置springcloud版本依赖
* 聚合各个子模块
* 代码请见pom文件

### eureka-server
* pom文件配置parent依赖
* pom只配置spring-cloud-starter-eureka-server依赖
* application.properties简单配置
* 代码见eureka-server模块

### config-server
* 添加依赖spring-cloud-config-server表示配置中心服务
* 添加依赖spring-cloud-starter-eureka表示往注册中心注册
* 添加依赖spring-cloud-starter-bus-amqp是因为springcloud-bus实现配置自动更新依赖rabbitmq的
* 添加依赖spring-boot-starter-security是为了鉴权,保证服务管理访问的安全性
* bootstrap.yml添加加密因子,而不是在application.yml中,是因为bootstrap.yml先于application.yml加载
* application.properties添加git仓库配置,rabbitmq配置,管理配置等,详情说明见代码配置文件
* 处理中文乱码问题,在resources文件添加META-INF文件夹,新增文件spring.factories,配置指定的文件加载器org.springframework.boot.env.PropertySourceLoader=com.gefangyu.util.MyPropertySourceLoader
* 敏感文件加密的前提需要提前下载**对应版本**的JCE加密jar,解压之后将local_policy.jar与US_export_policy.jar放到jdk安装目录下的jre下lib下的security目录即可.
* 配置说明username=张三,加密之后的配置是username={cipher}7d00e15439f8c96f7c908a43545d8c061a61a2bff76d68354869db5a77ebcd02,其中'{cipher}'前缀是告诉config-server这个是一个加密之后的配置,需要进行解密.后面一长串的数字就是加密之后的密文
* 如果不想鉴权访问刷新,加解密鉴权等,在application.properties中添加management.security.enabled=false即可关闭
* 更多详情见代码与配置文件注释.

### application-a(开启自动刷新功能)
* application.properties中配置security.basic.enabled=false,即关闭鉴权
* application.properties添加rabbitmq配置,修改刷新是基于消息队列进行通知的
* 默认添加依赖spring-cloud-starter-config,spring-cloud-starter-eureka
* 依赖需要添加spring-boot-starter-actuator,spring-cloud-starter-bus-amqp
* spring.cloud.config.profile=mysql,kafka 表示加载多个文件

### application-b(开启自动刷新功能)
* application.properties中配置security.basic.enabled=false,即关闭鉴权
* application.properties添加rabbitmq配置,修改刷新是基于消息队列进行通知的
* 默认添加依赖spring-cloud-starter-config,spring-cloud-starter-eureka
* 依赖需要添加spring-boot-starter-actuator,spring-cloud-starter-bus-amqp
* spring.cloud.config.profile=mysql 表示只加载一个文件

### application-c(不开启自动刷新功能)
* 默认添加依赖spring-cloud-starter-config,spring-cloud-starter-eureka
* spring.cloud.config.profile=mysql 表示只加载一个文件

## 6.注意事项
* 加载多个配置文件,多个配置文件存在相同的key,加载之后后面的会覆盖前面的,例如:两个配置文件都有password这个属性
* 对于配置文件加载之后初始化线程池这个有待进一步探究,即自动刷新只针对简单实用属性,对涉及到线程池类似的需要特殊处理TODO

## 7.参考文档
* 配置自动刷新详解<a href="https://blog.csdn.net/wtdm_160604/article/details/83720391">参考文档一</a>
* 配置中文乱码处理<a href="https://blog.csdn.net/sinat_38843093/article/details/79960777">参考文档二</a>