### 1.安装scala IDE

[下载地址](http://scala-ide.org/download/sdk.html)

### 2.安装sbt
- 2.1 [下载地址](http://www.scala-sbt.org/download.html)
- 2.2 将```“[你所安装的sbt路径]/sbt/bin”```添加到环境变量Path中

### 3.安装sbteclipse插件
- 3.1 找到```~/.sbt/0.13/plugins/plugins.sbt```(Linux)或```C:\Users\[用户名]\.sbt\0.13\plugins\plugins.sbt```(Windows)，若没有，则新建一个
- 3.2 在plugins.sbt中添加

```addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "4.0.0")```

- 3.3 

