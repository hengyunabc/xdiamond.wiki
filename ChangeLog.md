### v1.0.4

2016-10-03

* 修复了crash.cli依赖的问题 #11
* 修复xml请求 dtd的问题 #13
* 修复解析boolean 的问题 #22

### v1.0.3

2016-05-07

* 修复了在windows下，保存配置文件可能会失败的问题 #10

### v1.0.2

2016-05-01

* 禁掉fastjson的循环引用的支持，避免客户端可能出现反序列化失败 #6
* 内置支持spring boot里的`@ConfigurationProperties`
* 改进扫描Listener annotation的逻辑，避免`@Scope`为session/request的bean创建失败 #8
* Xdiamond client默认所有线程为daemon


### v1.0.1 

2016-03-25

* 把jar发布到maven仓库里：http://search.maven.org/#search%7Cga%7C1%7Cxdiamond
* groupId从`io.github.xdiamond` 改为`io.github.hengyunabc.xdiamond` ，包名没有修改
* 修复integer溢出可能导致client停止重连server的问题 #4