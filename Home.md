Welcome to the Shadowsocks wiki!

1.auto.sh是基于破瓦匠版本shadowsocksR自启动启动脚本.   
2.haproxy.cfg是haproxy的配置文件，利用国内的vps进行中转！也通过了iptables进行中转！下载文件的速度很稳定，保持在500kb/s上下。还是比较满意的。文件中的yourip与yourport.还有username:userpassword。更改为实际生产环境中的值，就可以拿来用了。
3.公司用来翻墙的梯子，用的是ss-panel原版，因为公司有许多人要用ios的系统翻。所以在服务器端，安装的是shadowsocks-py-mu完全兼容SS-Panel V3的Shadowsocks Python服务端.而我自己个人专用的则是用的shadowsocksR版，前端用的是魔改版的panel.速度吗，发现好像，南方这边开方度高，所以用原版的，如果没有被干扰，速度上要快过，加了混淆协议的shadowsockR.但是稳定就好。


## Ubuntu配置Shadowsocks和polipo实现终端代理

## 背景

场景一：  

这几天想配置PHP Laravel框架，Laravel框架需要Composer安装。结果安装Composer的时候遭遇到了GFW，光在浏览器上穿墙还不够，还要在终端上穿墙。
使用Shadowsocks在浏览器上穿墙很简单，但是在终端穿墙以前没接触过，这次花了5个小时搞定了。

利用linode翻墙安装相关配置时，哪速度，真是让人怀念。所以在局域网的一台机器上面开始动手了。

场景二：  

做开发的同学，应该都会经常接触终端，有些时候我们在终端会做一些网络操作，比如下载gradle包等，由于一些你懂我也懂的原因，某些网络操作不是那么理想，这时候我们就需要设置代理来自由地访问网络。
    
Shadowsocks是我们常用的代理工具，它使用socks5协议，而终端很多工具目前只支持http和https等协议，对socks5协议支持不够好，所以我们为终端设置shadowsocks的思路就是将socks协议转换成http协议，然后为终端设置即可。仔细想想也算是适配器模式的一种现实应用吧。
   
想要进行转换，需要借助工具，这里我们采用比较知名的polipo来实现。

> polipo是一个轻量级的缓存web代理程序。
   
前题是，已经在服务器端安装好了相关应用。

> Shadowsocks 是一个开源安全的 Socks5 代理，中文名称“影梭“，类似于 SSH 代理。与一度非常流行的基于 GAE 的科学上网方式相比，Shadowsocks 部署简单，使用灵活；同时与全局代理的 VPN 不同，Shadowsocks 可以仅针对浏览器代理，轻巧方便，如果说 VPN 是一把 ==屠龙宝刀==，那么 Shadowsocks 就是一把 ==瑞士军刀==，虽小巧但功能强大。

## 1.ubuntu安装shadowsocks

运行环境安装
```
sudo apt-get update
sudo apt-get install python-pip
sudo apt-get install python-setuptools m2crypto
```

接着安装shadowsocks


```
pip install shadowsocks
```
> 如果是ubuntu16.04 直接 (16.04 里可以直接用apt 而不用 apt-get 这是一项改进）


---

## 2.启动shadowsocks

安装好后，在本地我们要用到sslocal ，终端输入sslocal --help 可以查看帮助，像这样

![image](https://aitanlu.com/wp-content/uploads/2016/04/sslocal.png)


通过帮助提示我们知道各个参数怎么配置，比如 sslocal -c 后面加上我们的json配置文件，或者像下面这样直接命令参数写上运行。

比如 


```
sslocal -s 11.22.33.44 -p 50003 -k "123456" -l 1080 -t 600 -m aes-256-cfb
```


-s表示服务IP, -p指的是服务端的端口，-l是本地端口默认是1080, -k 是密码（要加""）, -t超时默认300,-m是加密方法默认aes-256-cfb，
  

为了方便我推荐直接用sslcoal -c 配置文件路径 这样的方式，简单好用。

我们可以在/home/mudao/ 下新建个文件shadowsocks.json  (mudao是我在我电脑上的用户名，这里路径你自己看你的)。内容是这样：
```
{
"server":"11.22.33.44",
"server_port":50003,
"local_port":1080,
"password":"123456",
"timeout":600,
"method":"aes-256-cfb"
}
```
确定上面的配置文件没有问题，然后我们就可以在终端输入


```
sslocal -c /home/mudao/shadowsocks.json
```


回车运行。如果没有问题的话，下面会是这样...

![image](https://aitanlu.com/wp-content/uploads/2016/04/sslocal-1.png)

---


## 3.开机后台自动运行ss

如果你上面可以代理上网了可以进行这一步，之前我让你不要关掉终端，因为关掉终端的时候代理就随着关闭了，之后你每次开机或者关掉终端之后，下次你再想用代理就要重新在终端输入这样的命令 sslocal  -c /home/mudao/shadowsocks.json ，挺麻烦是不？
   
我们现在可以在你的ubuntu上安装一个叫做supervisor的程序来管理你的sslocal启动。关于supervisor在前面介绍安装mod-ss-panel时，有介绍！


```
sudo apt-get install supervisor
```


安装好后我们可以在/etc/supervisor/目录下找到supervisor.conf配置文件，我们可以用以下命令来编辑


```
sudo gedit /etc/supervisor/supervisor.conf
```


在这个文件的最后加上以下内容


```
[program:shadowsocks]
command=sslocal -c /home/mudao/shadowsocks.json
autostart=true
autorestart=true
user=root
log_stderr=true
logfile=/var/log/shadowsocks.log
```

现在关掉你之前运行sslocal命令的终端，再打开终端输入


```
sudo service supervisor restart
```


然后去打开浏览器看看可不可以继续代理上网。你也可以用


```
ps -ef|grep sslocal
```


命令查看sslocal是否在运行。

这个时候我们需要在/etc下编辑一个叫rc.local的文件 ，让supervisor开机启动。


```
sudo gedit /etc/rc.local
```


在这个配置文件的


```
exit 0
```


前面一行加上 


```
service supervisor start
```


保存。

看你是否配置成功你可以在现在关机重启之后直接打开浏览器看是否代理成功。

[以上原文引自这里](https://aitanlu.com/ubuntu-shadowsocks-ke-hu-duan-pei-zhi.html)
---

## 4. 终端穿墙

浏览器能穿墙就已经能满足绝大多数需求了，但是有的时候终端也必须穿墙，就比如Composer。关于终端穿墙，本人尝试了很多种方案，比如Privoxy、Proxychains和Polipo，最后选择了Privoxy。
   
为什么终端需要单独穿墙呢？难道Shadowsock不能“全局”代理么？这个问题当时困惑了我很久，最后一句话点醒了我。
    
> Shadowsocks是一个使用SOCKS5（或者SOCK4之类）协议的代理，它只接受SOCKS5协议的流量，不接受HTTP或者HTTPS的流量。所以当你在Chrome上能穿墙的时候，是Proxy SwitchyOmega插件把HTTP和HTTPS流量转换成了SOCKS协议的流量，才实现了Shadowsocks的代理。而终端是没有这样的协议转换的，所以没法直接使用Shadowsock进行代理。
   
这时候就需要一个协议转换器，这里我用了Privoxy(我用privoxy没有成功！但是用polipo成功了)。


```
~$ sudo apt-get install privoxy
```


安装好后进行配置，Privoxy的配置文件在/etc/privoxy/config，这个配置文件中注释很多。

找到

```
listen-address
```
这一节，确认监听的端口号(这个端口号要跟1080区分开来，之前没有成功。估计就是因为把这个端口号改了)。

![image](http://www.linuxdiyf.com/linux/linux/uploads/allimg/160107/2-16010G61944145.jpg)

找到5.2. forward-socks4, forward-socks4a, forward-socks5 and forward-socks5t这一节，加上如下配置，注意最后的点号。

![image](http://www.linuxdiyf.com/linux/linux/linux/uploads/allimg/160107/2-16010G6195T27.jpg)

有关Privoxy的配置就结束了，重启一下Privoxy。


```
~$ sudo /etc/init.d/privoxy restart
```


接着配置一下终端的环境，需要如下两句。


```
~$ export http_proxy="127.0.0.1:8118"
~$ export https_proxy="127.0.0.1:8118"
```

为了方便还是在/etc/rc.local中添加如下命令，注意在exit 0之前。


```
sudo /etc/init.d/privoxy start
```


在/etc/profile的末尾添加如下两句。


```
export http_proxy="127.0.0.1:8118"
export https_proxy="127.0.0.1:8118"
```


---

## 5.Shadowsocks 转换 HTTP 代理

Shadowsocks 默认是用 Socks5 协议的，对于 ==Terminal== 的 get,wget 等走 Http 协议的地方是无能为力的，所以需要转换成 Http 代理，加强通用性，这里使用的转换方法是基于 Polipo 的。
  
输入命令安装 Polipo：


```
sudo apt-get install polipo
```
修改配置文件：


```
sudo gedit /etc/polipo/config
```
将下面的内容整个替换到文件中并保存：


```
# This file only needs to list configuration variables that deviate
# from the default values.  See /usr/share/doc/polipo/examples/config.sample
# and "polipo -v" for variables you can tweak and further information.
logSyslog = false
logFile = "/var/log/polipo/polipo.log"
 
socksParentProxy = "127.0.0.1:1080"
socksProxyType = socks5
 
chunkHighMark = 50331648
objectHighMark = 16384
 
serverMaxSlots = 64
serverSlots = 16
serverSlots1 = 32
 
proxyAddress = "0.0.0.0"
proxyPort = 8123
```
重启 Polipo：


```
/etc/init.d/polipo restart
```

**验证代理是否正常工作：**

```
export http_proxy="http://127.0.0.1:8123/"
curl www.google.com
```
如果正常，就会返回抓取到的 Google 网页内容。

第二种验证代理是否正常工作的方法：

安装完成就需要进行验证是否work。这里展示一个最简单的验证方法，打开终端，如下执行


```
07:56:24-androidyue/var/log$ curl ip.gs
当前 IP：125.39.112.15 来自：中国天津天津 联通
08:09:23-androidyue/var/log$ http_proxy=http://localhost:8123 curl ip.gs
当前 IP：210.140.193.128 来自：日本日本
```

> 如上所示，为某个命令设置代理，前面加上http_proxy=http://localhost:8123 后接命令即可。
注：8123是polipo的默认端口，如有需要，可以修改成其他有效端口。


#### 当前会话全局设置

如果嫌每次为每一个命令设置代理比较麻烦，可以为当前会话设置全局的代理。

即使用


```
export http_proxy=http://localhost:8123
```
即可。 

如果想撤销当前会话的http_proxy代理，使用

```
unset http_proxy

```

```
21:29:49-androidyue~$ curl ip.gs
当前 IP：125.39.112.14 来自：中国天津天津 联通
21:29:52-androidyue~$ export http_proxy=http://localhost:8123
21:30:07-androidyue~$ curl ip.gs
当前 IP：210.140.193.128 来自：日本日本 
21:30:12-androidyue~$ unset http_proxy
21:30:37-androidyue~$ curl ip.gs
当前 IP：125.39.112.14 来自：中国天津天津 联通
```

**如果想要更长久的设置代理，可以将**


```
export http_proxy=http://localhost:8123
```

加入.bashrc或者.bash_profile文件


另外，在浏览器中输入


```
http://127.0.0.1:8123/

```
便可以进入到 Polipo 的使用说明和配置界面。
   
设置浏览器和开机启动
   
最后就是将转换后的 Http 代理设置到浏览器中，地址是 127.0.0.1，端口 8123，代理类型当然是选择 Http 啦。对于 FireFor 用户来说，插件可以选择 AutoProxy 或 FoxyProxy

![image](http://xuhehuan.com/wp-content/uploads/2015/06/firefox_pan_proxy.jpg)

[配置polipo在原文在这里](http://xuhehuan.com/2119.html)



---
引申：

## 6.设置Git代理（接上面的polipo）

复杂一些的设置Git代理


```
git clone https://android.googlesource.com/tools/repo --config http.proxy=localhost:8123

Cloning into 'repo'...
remote: Counting objects: 135, done
remote: Finding sources: 100% (135/135)
remote: Total 3483 (delta 1956), reused 3483 (delta 1956)
Receiving objects: 100% (3483/3483), 2.63 MiB | 492 KiB/s, done.
Resolving deltas: 100% (1956/1956), done.
```
  
其实这样还是比较复杂，因为需要记忆的东西比较多，


下面是一个更简单的实现
   
首先，在.bashrc或者.bash_profile文件加入这一句。
  

```
gp=" --config http.proxy=localhost:8123"
```
  
然后  

执行source操作，更新当前bash配置。
  
更简单的使用git的方法
  

```
git clone  https://android.googlesource.com/tools/repo $gp

Cloning into 'repo'...
remote: Counting objects: 135, done
remote: Finding sources: 100% (135/135)
remote: Total 3483 (delta 1956), reused 3483 (delta 1956)
Receiving objects: 100% (3483/3483), 2.63 MiB | 483 KiB/s, done.
Resolving deltas: 100% (1956/1956), done.
```


[在git终端mac终端加入代理原文引自这里]http://droidyue.com/blog/2016/04/04/set-shadowsocks-proxy-for-terminal/)
