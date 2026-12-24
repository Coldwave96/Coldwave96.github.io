---
title: Vulnhub - DerpNStink の Write-Up
date: 2020-06-08 11:48:02
categories:
- WriteUPs
- Vulnhub
tags:
- Web
- DC Series
---
## 前言

[Vulnhub](https://www.vulnhub.com/)之[DerpNStink](https://www.vulnhub.com/entry/derpnstink-1,221/)的Write-up。

<!-- more -->

## Step 1

寻找靶机地址：

<center>
    <img src="/img/DerpNStink/DerpNStink1.png" width="850">
</center>

扫描开放的端口和服务：

<center>
    <img src="/img/DerpNStink/DerpNStink2.png" width="850">
</center>

## Step 2

21端口开放了vsftpd服务，之前这个服务是存在远程命令执行漏洞的，不过想要利用这个漏洞需要获得一个账号。

除此之外还有22端口的ssh服务和80端口的http服务，先从http服务开始：

<center>
    <img src="/img/DerpNStink/DerpNStink3.png" width="850">
</center>

主页比较可爱，查看源码在最下面找到flag1:

<center>
    <img src="/img/DerpNStink/DerpNStink4.png" width="850">
</center>

## Step 3

扫描网站目录发现一个比较奇特的地址：

<center>
    <img src="/img/DerpNStink/DerpNStink5.png" width="850">
</center>

访问一下发现下面的界面信息：

<center>
    <img src="/img/DerpNStink/DerpNStink6.png" width="850">
</center>

<center>
    <img src="/img/DerpNStink/DerpNStink7.png" width="850">
</center>

根据提示在hosts文件里添加本地dns：`172.16.83.139 derpnstink.local`。然后再次进行目录爆破：

<center>
    <img src="/img/DerpNStink/DerpNStink8.png" width="850">
</center>

找到数据库界面的地址。还找到一个新的界面，如提示所说的WordPress搭建的Blog。

<center>
    <img src="/img/DerpNStink/DerpNStink9.png" width="850">
</center>

<center>
    <img src="/img/DerpNStink/DerpNStink10.png" width="850">
</center>

通过wpscan扫描发现了该站点使用了plugin：

<center>
    <img src="/img/DerpNStink/DerpNStink11.png" width="850">
</center>

以及该站点的用户：

<center>
    <img src="/img/DerpNStink/DerpNStink12.png" width="850">
</center>

## Step 4

一般wordpress靶机装了插件的，基本都会有插件漏洞，找了一下：

<center>
    <img src="/img/DerpNStink/DerpNStink13.png" width="850">
</center>

果然，版本也完美匹配，应该就是这个漏洞了，去找一下利用工具：

<center>
    <img src="/img/DerpNStink/DerpNStink14.png" width="850">
</center>

可是看下利用模块，需要一个wordpress的账户和密码：

<center>
    <img src="/img/DerpNStink/DerpNStink15.png" width="850">
</center>

只能结合枚举出来的两个用户尝试爆破了：

<center>
    <img src="/img/DerpNStink/DerpNStink16.png" width="850">
</center>

居然admin/admin……行吧。万事俱备，MSF走起：

<center>
    <img src="/img/DerpNStink/DerpNStink17.png" width="850">
</center>

成功获得shell，尝试了下直接找flag文件没有找到，那只能看一些敏感文件获取更多的信息，在wp-config.php文件里找到数据库登录名和密码：

<center>
    <img src="/img/DerpNStink/DerpNStink18.png" width="850">
</center>

结合之前目录爆破找到的phpmyadmin地址登录到数据库中，找到flag2：

<center>
    <img src="/img/DerpNStink/DerpNStink19.png" width="850">
</center>

## Step 5

同时在user表中获得两个账户的密码：

<center>
    <img src="/img/DerpNStink/DerpNStink20.png" width="850">
</center>

尝试破解密码：

<center>
    <img src="/img/DerpNStink/DerpNStink21.png" width="850">
</center>

root破解出来当然就是admin，unclestinky密码破解出来是wedgie57：

<center>
    <img src="/img/DerpNStink/DerpNStink22.png" width="850">
</center>

尝试了ssh发现不行，突然想起来还有个ftp服务，那么getshell？好像我们已经拿过shell了，也许是个高权限的shell？呵，发现3.0.4版本没有远程命令执行漏洞......尴尬，还以为自己早就未卜先知了==

那就正常登录看看有什么，用unclestinky账户登录一直失败，想起来webnotes/info.txt界面又个账户名叫stinky，异想天开的用这个试了一下，然后就进去了==

在里面找到一段对话：

<center>
    <img src="/img/DerpNStink/DerpNStink23.png" width="850">
</center>

然后进了无数个ssh文件夹之后找到一个key.txt：

<center>
    <img src="/img/DerpNStink/DerpNStink24.png" width="850">
</center>

ssh的登录凭证，总算找到了一点东西了。用这个凭证登录ssh：

<center>
    <img src="/img/DerpNStink/DerpNStink25.png" width="850">
</center>

好吧，`chmod 600 key.txt`去掉其他用户的read权限后再次登陆：

<center>
    <img src="/img/DerpNStink/DerpNStink26.png" width="850">
</center>

终于进来了，找下有什么东西，首先是flag3:

<center>
    <img src="/img/DerpNStink/DerpNStink27.png" width="850">
</center>

还有一个pcap文件：

<center>
    <img src="/img/DerpNStink/DerpNStink28.png" width="850">
</center>

## Step 6

下载到本地看下是什么：

<center>
    <img src="/img/DerpNStink/DerpNStink29.png" width="850">
</center>

用wireshark打开发现是一段时间内的数据包，根据pcap包的名字结合之前在ftp里找到的那段对话，不难发现这段数据包中可能包含mrderp修改的账号和密码信息。

在pcap文件中寻找一番，终于发现了用户名和密码：

<center>
    <img src="/img/DerpNStink/DerpNStink30.png" width="850">
</center>

经过尝试发现该用户名和密码可以登录ssh服务：

<center>
    <img src="/img/DerpNStink/DerpNStink31.png" width="850">
</center>

通过`sudo -l`命令查看有什么可以利用的提权方式：

<center>
    <img src="/img/DerpNStink/DerpNStink32.png" width="850">
</center>

得知mrderp用户可以通过sudo命令在/home/mrderp/binaries/文件下执行derpy*的命令。所以我们创建binaries文件夹：

<center>
    <img src="/img/DerpNStink/DerpNStink33.png" width="850">
</center>

再创建derpy.sh文件，向里面写入：

<center>
    <img src="/img/DerpNStink/DerpNStink34.png" width="850">
</center>

最后赋予该文件执行权限后通过sudo执行即可获取root权限：

<center>
    <img src="/img/DerpNStink/DerpNStink35.png" width="850">
</center>

最终找到flag.txt文件：

<center>
    <img src="/img/DerpNStink/DerpNStink36.png" width="850">
</center>

至此，该靶机4个flag已经全部找到。