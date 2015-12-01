### 1.安装scala IDE

[下载地址](http://scala-ide.org/download/sdk.html)

### 2.安装sbt
- 2.1 [下载地址](http://www.scala-sbt.org/download.html)
- 2.2 将```“[你所安装的sbt路径]/sbt/bin”```添加到环境变量Path中

### 3.安装sbteclipse插件
- 3.1 找到```~/.sbt/0.13/plugins/plugins.sbt```(Linux)或```C:\Users\[用户名]\.sbt\0.13\plugins\plugins.sbt```(Windows)，若没有，则新建一个
- 3.2 在plugins.sbt中添加```addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "4.0.0")```
- 详情见[https://github.com/typesafehub/sbteclipse](https://github.com/typesafehub/sbteclipse)

### 4.导入sbt项目
- 4.1 在命令行打开sbt项目的根目录文件夹
- 4.2 输入命令```sbt```，进入sbt控制台
- 4.3 输入命令```eclipse```，构建项目
- 4.4 在scala IDE中导入项目：File → Import → General/Existing Project into Workspace
- 4.5 更新依赖时，在build.sbt中添加依赖信息，然后在sbt控制台中输入命令```update```,```eclipse```
- 详情见[scala IDE官网](http://scala-ide.org/docs/current-user-doc/gettingstarted/index.html)

