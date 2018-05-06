 	依赖、继承、组合
1）依赖
<dependency>
<groupId>junit</groupId>
<artifactId>junit</artifactId>
<version>4.0</version>
</dependency>
2）继承
<parent>
<groupId>com.xx</groupId>
<artifactId>parent</artifactId>
<version>2.0</version>
<relativePath>../parent</relativePath>
</parent>
3）组合
<modules>
<module>child-project1<module>
<module>child-project2<module>
</modules>

 	版本号规范
Maven有发布版本（也称正式版本）与非发布版本（也称开发版本）的区别。
规范：发布版本由数字、字母、小数点和短横线组成，非发布版本由 -SNAPSHOT 后缀组成。
发布版本示例：1.0.0  1.1.0-RELEASE
非发布版本示例：1.0.0-SNAPSHOT
Maven在执行部署时可以自动识别版本规范，将正式版本部署到Releases仓库，非正式版本部署到Snapshots仓库。Releases仓库禁止重复部署相同坐标的Jar包。如果有新的版本要发布，必须升级版本号，否则会收到HTTP 400错误。

示例：我们已经发布了下面坐标的Jar包
  <groupId>com.huawei.it.isearch</groupId>
  <artifactId>hadoop</artifactId>
  <version>1.0.0</version>
现在这个包已经有代码修改，需要再次发布，那么必须升级版本号。

可以通过修改 pom.xml 里的 version 节点，或者 maven deploy 命令里的 -Dversion 参数实现版本升级。推荐：使用 maven-release-plugin 插件来管理版本的自动升级。

 	依赖范围
	<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>servlet-api</artifactId>
			<version>2.5</version>
			<scope>provided</scope>
	</dependency>
compile:编译依赖，默认的依赖方式，在编译（编译项目和编译测试用例），运行测试用例，运行（项目实际运行）三个阶段都有效，典型有spring-core等jar。
test:测试依赖，只在编译测试用例和运行测试用例有效，典型地有JUnit。
provided:对于编译和测试有效，不会打包进发布包中，典型的例子为servlet-api,一般的web工程运行时都使用容器的servlet-api。
runtime:只在运行测试用例和实际运行时有效，典型地是jdbc驱动jar包。
system: 不从maven仓库获取该jar,而是通过systemPath指定该jar的路径。
import: 用于一个dependencyManagement对另一个dependencyManagement的继承。

 	依赖传递及冲突处理
1、依赖传递
A -> B B->C  A不需要引入C，会自动引入C。

A->B->X(1.0)
A->D->X(2.0)
路径长度一致，引入第一个X(1.0)
A->B->C->X(1.0)
A->D->X(2.0)
最短路径引入X(2.0)

2、依赖冲突处理
排除依赖
A->B->C(1.0)
不想使用C(1.0)，可在B中排除C(1.0)，并在A中引入C(2.0)

settings.xml
Maven的配置不想只给一个项目使用，可以将配置写在settings文件里，应用于多个项目，分发给多个用户使用。settings.xml可以写入仓库位置、认证信息等。如下是settings.xml顶层概览。
 
servers
用来下载和部署的仓库是用pom中的repositories和distributionManagement元素来定义的。但是某些配置例如username和password就不应该随着pom.xml来分配了。这种类型的信息应该保存在构建服务器中的settings.xml中。
 

mirrors
 

mirrors指定了maven仓库镜像，一般是一个更快速度的镜像。并通过mirrorOf可以控制多个仓库的访问。官方镜像仓库是：
http://repo.maven.apache.org/maven2 hosted in the US
http://uk.maven.org/maven2 hosted in the UK.

mirrorOf

 	*:使用一个仓库，所有的构件都从该镜像仓库download。这个仓库需要包含所有的构件，或者代理到一个仓库group。  
即使配了多个repository，也不会从这些repository中下载构件。
 	repo,repo1 : repo or repo1 
 	*,!repo1 : everything except repo1

 
意思是，除了nexus/nexus-snapshot/nexus-plugin-snapshot都通过nexus-sit镜像仓库下载，如果找不到，就从nexus/nexus-snapshot/nexus-plugin-snapshot这些repo找。
mirrorOf详解：
http://maven.apache.org/guides/mini/guide-mirror-settings.html

proxies
 

profiles
settings.xml中的profile是pom.xml中的profile的简洁形式。它包含了激活(activation)，仓库(repositories)，插件仓库(pluginRepositories)和属性(properties)元素
如果settings中的profile被激活，那么它的值将重载POM或者profiles.xml中的任何相等ID的profiles。

 	repositories
仓库是maven构建本地项目的远程仓库集合。当profile被激活，就会在该仓库寻找匹配的构件(jar)。

 	pluginRepositories类似repositories，不过一个是构件仓库，一个是插件仓库。
 

 	properties

Maven的属性是值占位符，如果x是一个属性的话，那么它的值在pom中可以使用${x}来访问。
如在pom中访问${maven.compiler.source}
 

 	activeProfiles
激活对应的profile(根据profile id匹配)。
 
以上，是settings.xml的介绍，参考如下
http://maven.apache.org/settings.html
http://maven.apache.org/ref/3.5.3/maven-settings/settings.html
Nexus 私服
Nexus私服作为一种特殊的远程仓库为Maven提供仓库服务，当Maven需要下载构件的时候从私服请求，若私服上不存在，则从外部远程仓库下载，缓存到私服上后，再为maven的下载请求提供服务，此外，一些无法从外部下载的构件也能从本地上传到私服供其他用户使用。即构件搜索顺序：本地仓库、私服、中央仓库。
Nexus包括多种仓库概念，包括代理仓库（proxy）、宿主仓库（host）、仓库组（group）等，每一种仓库都提供了配置参数供用户定制，目前Nexus支持maven2/npm等私有仓库。

Nexus 私服搭建请搜索，简单来说就是下载、启动，然后在web页面做部分配置，如下：

 

 	maven2 构件发布
1、mvn deploy 
1）	pom文件指定要deploy的仓库地址
 
2）settings.xml 配置仓库认证信息
 
经常deploy失败，提示未授权，请检查使用的settings.xml文件。

2、手工deploy

mvn deploy:deploy-file
           -Dfile=xxx.jar
           -DgroupId="com.huawei.it"
           -DartifactId="legacy"
           -Dversion="1.0"
           -Durl=http://xx/nexus/content/repositories/releases/
           -DrepositoryId="nexus"
           --settings ./settings.xml <!—可选，指定settings-->


 	npm 构建发布
1）新建deploy.txt，存入nexus用户名/密码
 

2）cmd执行如下命令加密
certutil -encode deploy.txt deploy1.txt
 
ZGVwbG95OmRlcGxveQ==

3）.npmrc配置
 

4）npm publish
参考：https://books.sonatype.com/nexus-book/2.13/reference/npm-deploying-packages.html

