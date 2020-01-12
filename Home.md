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
   * JCE加密 [下载地址](https://www.oracle.com/technetwork/java/javase/downloads/jce-all-download-5170447.html)
*    该jar主要用于对敏感信息加密与加密,让config-server自行处理.

## 5.各个模块说明
### 父pom.xml
* 统一配置springboot版本依赖
* 统一配置springcloud版本依赖
* 聚合各个子模块
代码如下:
`<?xml version="1.0" encoding="UTF-8"?>`
`<project xmlns="http://maven.apache.org/POM/4.0.0"`
         `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
         `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`
    `<modelVersion>4.0.0</modelVersion>`

    `<groupId>com.gefangyu</groupId>`
    `<artifactId>springcloud-config-demo</artifactId>`
    `<version>1.0-SNAPSHOT</version>`
    `<packaging>pom</packaging>`

    `<!-- Spring Boot 父依赖 -->`
    `<parent>`
        `<groupId>org.springframework.boot</groupId>`
        `<artifactId>spring-boot-starter-parent</artifactId>`
        `<version>1.5.14.RELEASE</version>`
        `<relativePath />`
    `</parent>`

    `<properties>`
        `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`
        `<java.version>1.8</java.version>`
        `<spring.cloud.version>Camden.SR7</spring.cloud.version>`
        `<spring.boot.version>1.5.14.RELEASE</spring.boot.version>`
    `</properties>`

    `<dependencyManagement>`
        `<dependencies>`
            `<dependency>`
                `<groupId>org.springframework.cloud</groupId>`
                `<artifactId>spring-cloud-dependencies</artifactId>`
                `<version>Edgware.SR3</version>`
                `<type>pom</type>`
                `<scope>import</scope>`
            `</dependency>`
        `</dependencies>`
    `</dependencyManagement>`

    `<!-- 聚合子模块 -->`
    `<modules>`
        `<module>eureka-server</module>`
        `<module>config-server</module>`
        `<module>application-a</module>`
        `<module>application-b</module>`
        `<module>application-c</module>`
    `</modules>`
`</project>`



## 6.注意事项

## 7.参考文档