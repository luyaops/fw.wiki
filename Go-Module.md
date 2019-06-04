## 在项目中使用 Go Module
从1.11开始支持go modules机制。这个机制起到了项目的版本控制目的。并且会在1.13开始默认开启。


### 目前的版本是需要手工开启go modules。
修改/etc/profile，开启go modules和GOPOXY（速度很快，不用纠结包的下载）：

```bash
export GOPATH=/home/adrootrr/opt/go                
export GOROOT=/usr/local/go
export GOTOOLS=$GOROOT/pkg/tool
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
# Enable the go modules feature
export GO111MODULE=on
# Set the GOPROXY environment variable
export GOPROXY=https://goproxy.io
执行：
source /etc/profile
```
## go mod命令 
```bash
download    download modules to local cache (下载依赖的module到本地cache))
edit        edit go.mod from tools or scripts (编辑go.mod文件)
graph       print module requirement graph (打印模块依赖图))
init        initialize new module in current directory (再当前文件夹下初始化一个新的module, 创建go.mod文件))
tidy        add missing and remove unused modules (增加丢失的module，去掉未用的module)
vendor      make vendored copy of dependencies (将依赖复制到vendor下)
verify      verify dependencies have expected content (校验依赖)
why         explain why packages or modules are needed (解释为什么需要依赖)
```
开始 go module后。gopath原来的src作用就没有了。go get下载的包都会在$GOPATH/pkg/mod/，install的二进制文件还是在$GOPATH/bin。
现在自己的项目就可以脱离gopath了。
## 下面我演示下本仓库的项目用go modules搭建起来
不用go get来下代码了。因为在src里不会有了。直接clone luyaops的仓库
```
# 项目目录可以任意
mkdir -p GoProjects/luyaops
cd GoProjects/luyaops
# 拉取远程代码：
git clone https://github.com/luyaops/api-gateway.git
git clone https://github.com/luyaops/example.git
git clone https://github.com/luyaops/fw.git
git clone https://github.com/luyaops/cmdb.git
```

打开goland，据说目前ide支持gomodule的最好的就是goland

![](https://github.com/luyaops/vendor/blob/master/img/gm.png)

Goland：file ==> settings==> Go
![](https://github.com/luyaops/vendor/blob/master/img/gm1.png)

代理用https://goproxy.io.

初始化：
分别进入4个仓库中。执行
```
go mod init
```
生成以下文件。
```
./api-gateway/go.mod
./fw/go.mod
./example/go.mod
./cmdb/go.mod
```
在4个仓库里执行
```bash
整理依赖包
go mod tidy
会输出提示
go: finding github.com/gogo/protobuf/proto latest
go: finding github.com/luyaops/fw/common/etcd latest
go: finding github.com/luyaops/fw/core latest
go: finding github.com/luyaops/fw/common/constants latest
go: finding github.com/luyaops/fw/common/log latest
go: finding github.com/luyaops/fw/common/config latest
go: finding google.golang.org/grpc v1.21.0
...
```
如果想缓存到vendor目录
```
go mod vendor
```
第一次执行依赖包会比较多。所以用时比较长。实在等不起断掉过一会再执行。  
或者手工按照自己需要的包去一个一个的go get -u xxxx/xxx，个人感觉这样比较快，可能用go mod tidy他还有一些其他的操作什么的。  
go get 的时候在你的项目下执行。有生成go.mod的那个目录。modules模式下go get也是根据go env使用proxy的。  

还有一种简单的方法。用goland ide的提示。
![](https://github.com/luyaops/vendor/blob/master/img/gm2.png)
