# 自主在线学习平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/53054) · [GitHub](https://github.com/ouyangxiaobai/self-paced-learning-boot) · [Gitee](https://gitee.com/asdfasdasdfe/self-paced-learning-boot)

课程资料、视频和讨论分别由 CourseFileController、CourseVideoController 和 DiscussController 处理。教师维护课程资源，学员进入课程后浏览内容并参与讨论。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 平台登录

![平台登录](docs/1.png)

### 课程查询

![课程查询](docs/2.png)

### 课程视频界面

![课程视频界面](docs/3.png)

### 讨论内容

![讨论内容](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 13 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE learn CHARACTER SET utf8mb4;
USE learn;
SOURCE schema.sql;
~~~

## 部署应用

修改 [应用属性](src/main/resources/application.properties) 中的数据库连接。使用 JDK 8 和 Maven 执行 `mvn clean package`，将 WAR 以 learn.war 部署至 Tomcat 8.5。原配置端口 8080，访问上下文为 /learn，入口类为 LearnApplication。

请勿将本机数据库口令提交到仓库。

## 功能检查

录入一门测试课程，上传自有资料和短视频。切换到学员端检查资源能否打开，再发起讨论。截图中出现的视频素材不随源码分发。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
