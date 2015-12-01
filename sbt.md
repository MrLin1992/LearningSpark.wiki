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
- 4.5 更新依赖时，①在build.sbt中添加依赖信息，然后在sbt控制台中输入命令②```update```,③```eclipse``` 
- 详情见[scala IDE官网](http://scala-ide.org/docs/current-user-doc/gettingstarted/index.html)

**注：**在```[你所安装的sbt路径]/sbt/conf/sbtopts```中添加
```scala
[repositories]
  local
  oschina:http://maven.oschina.net/content/groups/public/ 
```
可以加速依赖更新速度
### 5.新建sbt项目
- 5.1 使用np插件(生成目录结构)
  - 在3.1的```plugins.sbt```里添加：```addSbtPlugin("me.lessis" % "np" % "0.2.0")```
  - 在```~/.sbt/0.13```目录下新建np.sbt，添加```seq(npSettings: _*)```
  - 还可以在上面的np.sbt中为org、version等设置默认值
```scala
seq(npSettings:_*)

(NpKeys.defaults in (Compile, NpKeys.np)) ~= {
  _.copy(org="com.hh", version="0.1.0-SNAPSHOT")
}
```
  - 详情见[https://github.com/softprops/np](https://github.com/softprops/np)

- 5.2 新建一个文件夹
- 5.3 在命令行打开该文件夹，输入命令```sbt```，进入sbt控制台
- 5.4 输入命令```np name:my-scala-application```，新建一个名为my-scala-application的sbt项目
