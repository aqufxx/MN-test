### Mr.number 后台服务

#### 技术栈
- Spring Boot 3
- Sa-Token [文档地址](https://sa-token.cc/ "文档地址")
- MyBatis Plus [文档地址](https://baomidou.com/ "文档地址")
- Hu-tool [文档地址](https://doc.hutool.cn/ "文档地址")
- Lombok
- Swagger 3 & SpringDoc OpenApi

#### 开发环境
- jdk 21 支持虚拟线程

#### 启动项目
- 默认启动的是`prod`环境，需要修改IDE的启动参数配置为`dev`

#### 打包项目
- 使用IDE默认的`package`打包，默认为`prod`环境
- 如需打包其他环境，在`pom.xml`中`profiles`修改打包环境
  - 也可以使用mvn命令及参数打包

#### mvn打包命令
```shell

# 打包生产环境
mvn clean package -Pprod

# 打包测试环境
mvn clean package -Ptest

# 打包开发环境
mvn clean package -Pdev
```

### 注意
#### Spring Boot 3 将所有底层依赖项从Java EE迁移到了Jakarta EE
#### 所有`javax.xxx`需要替换成`jakarta.xxx`
