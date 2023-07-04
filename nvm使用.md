### 1. nvm下载安装
nvm-setup.zip：这是一个安装包，下载之后点击安装
### 2. 配置nvm和[node](https://so.csdn.net/so/search?q=node&spm=1001.2101.3001.7020)下载的镜像源
* 打开安装nvm的文件夹
* 默认安装位置：（C:\Users\Administrator\AppData\Roaming\nvm）
* 打开setting.txt文件，设置nvm和node镜像源
* node_mirror: https://npm.taobao.org/mirrors/node/
* npm_mirror: https://npm.taobao.org/mirrors/npm/
* ![image](https://user-images.githubusercontent.com/112628282/187908634-7b17f23a-b660-4712-8fb7-2d28bcfb3333.png)
### 3.使用nvm
* nvm arch ：显示node是运行在32位还是64位。
* nvm install <version> [arch] ：安装node， version是特定版本也可以是最新稳定版本latest。可选参数arch指定安装32位还是64位版本，默认是系统位数。可以添加--insecure绕过远程服务器的SSL。
* nvm list [available] ：显示已安装的列表。可选参数available，显示可安装的所有版本。list可简化为ls。
* nvm on ：开启node.js版本管理。
* nvm off ：关闭node.js版本管理。
* nvm proxy [url] ：设置下载代理。不加可选参数url，显示当前代理。将url设置为none则移除代理。
* nvm node_mirror [url] ：设置node镜像。默认是[https://nodejs.org/dist/](https://links.jianshu.com/go?to=https%3A%2F%2Fnodejs.org%2Fdist%2F)。如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。
* nvm npm_mirror [url] ：设置npm镜像。[https://github.com/npm/cli/archive/](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fnpm%2Fcli%2Farchive%2F)。如果不写url，则使用默认url。设置后可至安装目录settings.txt文件查看，也可直接在该文件操作。
* nvm uninstall <version> ：卸载指定版本node。
* nvm use [version] [arch] ：使用制定版本node。可指定32/64位。
* nvm root [path] ：设置存储不同版本node的目录。如果未设置，默认使用当前目录。
* nvm version ：显示nvm版本。version可简化为v。
### 4.错误处理
* ![image](https://user-images.githubusercontent.com/112628282/187909050-279ff460-c09c-4aea-b046-c86dbbaa988d.png)
* node版本下载完成后放入nvm文件夹，下载地址：https://npm.taobao.org/mirrors/node/
* 安装nvm之后node不可用，“node”不是内部或外部命令，也不是可运行的程序或批处理文件，文件目录下创建nodejs空文件夹，不要放任何东西，然后修改环境变量；
* ![image](https://github.com/yinshaohuaGIT/nvm-windows/assets/112628282/e229f38f-35e5-4075-a898-ab732d5b2882)
* 配置环境变量(可通过 window+r —> sysdm.cpl —> 高级 —>环境变量)

* NVM_HOME=H:application vm vm所在目录
* NVM_SYMLINK=H:application vm odejs 快捷方式所在的目录
* PATH += %NVM_HOME%;%NVM_SYMLINK%;


