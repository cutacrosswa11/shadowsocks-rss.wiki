# 【第1个一键部署ssr代码】
```
yum -y install wget

wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh

chmod +x shadowsocksR.sh

./shadowsocksR.sh 2>&1 | tee shadowsocksR.log

```
———————————————————代码分割线————————————————

上面的代码总共有4行（显示5行），复制时要一起复制下来，以下脚本类似。如果要卸载直接输入命令：./shadowsocks-go.sh uninstall

演示开始：复制代码粘贴到vps服务器里，按回车键，进入部署。

按照如下提示，输入想设置的密码，按回车键进入下一步 (密码建议用复杂点的字母组合，图中的密码只是作为演示用)

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/1.png)

按照如下提示，输入想设置的端口（3～4位即可），按回车键进入下一步

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/2.png)

按照如下提示，选择想设置的加密方式，括号里面是默认的加密方式，想设置默认的话直接按回车键。这里选择数字2（和默认一样）的aes-256-cfb的加密方式

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/3.png)

按照如下提示，选择想设置的协议插件，默然的是origin（支持SS客户端），我们选择SSR客户端的协议插件：3

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/4.png)

按照如下提示，选择想设置的混淆插件，默然的是plain（支持SS客户端）
注意：有的地区需要把混淆设置成plain才好用。因为混淆不总是有效果，要看各地区的策略的，有时候不混淆（plain）让其看起来像随机数据更好。（2017.12.1最新补充：图中演示的tls 1.2_ticket_auth已失效，会出现断流的情况，可以换用其它的混淆方式，或者不混淆，设置成plain）

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/5.png)

按照如下提示，按任意键进行自动部署

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/6.png)

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/7.png)

上图表示部署成功。从上往下依次为SSR帐号的IP、端口、密码、协议插件、混淆插件和加密方式。

最后可以重启服务器确保部署生效。重启需要在命令栏里输入reboot ，输入命令后稍微等待一会服务器就会自动重启，一般重启过程需要2～5分钟，重启过程中Xshell会自动断开连接，等VPS重启好后才可以用Xshell软件进行连接。如果部署过程中卡在某个位置超过10分钟，可以用xshell软件断开，然后重新连接你的ip，再复制代码进行部署。

这个脚本的图文演示就结束了，图中的IP仅作演示用，教程发布后会失效。有人想了，我以后有想修改密码或者端口的需求怎么办？这个脚本修改密码和端口不是很方便，需要把最初的部署代码重新输入一遍，即从头到尾部署一遍即可。

# 【第2个一键部署ssr代码】

CentOS/Debian/Ubuntu ShadowsocksR单/多端口一键管理脚本：
```
yum -y install wget

wget -N --no-check-certificate https://softs.fun/Bash/ssr.sh && chmod +x ssr.sh && bash ssr.sh
```
备用下载地址：
```
yum -y install wget

wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssr.sh && chmod +x ssr.sh && bash ssr.sh
```
———————————————————代码分割线————————————————

复制上面的代码到VPS服务器里，安装脚本后，以后只需要运行这个快捷命令就可以出现下图的界面进行设置，快捷管理命令为：bash ssr.sh

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/8.png)

如上图出现管理界面后，输入数字1来安装SSR服务端。如果输入1后不能进入下一步，那么请退出xshell，重新连接vps服务器，然后输入快捷管理命令bash ssr.sh 再尝试。

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/9.png)

根据上图提示，依次输入自己想设置的端口和密码 (密码建议用复杂点的字母组合，图中的密码只是作为演示用)，回车键用于确认

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/10.png)

如上图，选择想设置的加密方式，比如10，按回车键确认

接下来是选择协议插件，如下图：

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/11.png)


![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/12.png)

选择并确认后，会出现上图的界面，提示你是否选择兼容原版，这里的原版指的是SS客户端，可以根据需求进行选择，演示选择n

之后进行混淆插件的设置。注意：有的地区需要把混淆设置成plain才好用。因为混淆不总是有效果，要看各地区的策略的，有时候不混淆（plain）让其看起来像随机数据更好。（2017.12.1最新补充：图中演示的tls 1.2_ticket_auth已失效，会出现断流的情况，可以换用其它的混淆方式，或者不混淆，设置成plain）

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/13.png)

进行混淆插件的设置后，会依次提示你对设备数、单线程限速和端口总限速进行设置，默认值是不进行限制，个人使用的话，选择默认即可，即直接敲回车键。

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/14.png)

之后代码就正式自动部署了，到下图所示的位置，提示你下载文件，输入：y

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/15.png)

耐心等待一会，出现下面的界面即部署完成：

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/16.png)


![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/17.png)

根据上图就可以看到自己设置的SSR账号信息，包括IP、端口、密码、加密方式、协议插件、混淆插件。如果之后想修改账号信息，直接输入快捷管理命令：bash ssr.sh 进入管理界面，选择相应的数字来进行一键修改。例如：

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/18.png)


![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/19.png)

第2个脚本的演示结束。

# 一键加速VPS服务器

此加速教程为谷歌BBR加速 ，vultr的服务器可以装谷歌bbr。

按照第二步的步骤，重新连接服务器ip，登录成功后，在命令栏里粘贴以下代码：

【谷歌BBR加速教程】
```
yum -y install wget

wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh

chmod +x bbr.sh

./bbr.sh
```

把上面整个代码复制后粘贴进去，不动的时候按回车，然后耐心等待，最后重启vps服务器即可。

演示开始，如图：

复制并粘贴代码后，按回车键确认

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/20.png)

如下图提示，按任意键继续部署

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/21.png)


![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/22.png)

部署到上图这个位置的时候，等待3～6分钟

![](https://github.com/cutacrosswa11/wiki-image/blob/master/image/ssr/23.png)

最后输入y重启服务器或者手动输入代码reboot来确保加速生效。

#【客户端下载】

第一次电脑系统使用SSR/SS客户端时，如果提示你需要安装NET Framework 4.0，网上搜一下这个东西，安装一下即可。NET Framework 4.0是SSR/SS的运行库，没有这个SSR/SS客户端无法正常运行。有的电脑系统可能会自带NET Framework 4.0。

Windows SSR客户端 [下载地址](https://github.com/shadowsocksr-backup/shadowsocksr-csharp/releases) [备用下载地址](https://nofile.io/f/6Jm7WJCyOVv/ShadowsocksR-4.7.0-win.7z)

MAC SSR客户端 [下载地址](https://github.com/shadowsocksr-backup/ShadowsocksX-NG/releases) [备用下载地址](https://nofile.io/f/jgMWFwCBonU#ab0d3c3b6ac54482)

Linux客户端一键安装配置 [使用脚本](https://github.com/the0demiurge/CharlesScripts/blob/master/charles/bin/ssr) (使用方法见注释) 或者采用图形界面的linux [ssr客户端](https://github.com/erguotou520/electron-ssr/releases)

安卓 SSR客户端 [下载地址](https://github.com/shadowsocksr-backup/shadowsocksr-android/releases) [备用下载地址](https://nofile.io/f/rvTJoj0h5GC/shadowsocksr-release.apk)