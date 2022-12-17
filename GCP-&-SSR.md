Welcome to the VPS-SSR wiki!

----------------------------------------------

**1. 如何在谷歌云上搭建SSR服务器？**

进入谷歌云平台GCP: Google Cloud Platform - https://console.cloud.google.com

Navigation Menu/ Compute Engine/ VM instance

创建VM

Region: 

Machine Type: 1 vCPU

Boot Disk: Debian GNU/Linux 9 (stretch) 或者 Ubuntu 14.04 LTS

Firewall: 勾选Allow HTTP traffic & Allow HTTPS traffic

创建

SSH/ Open in browser window 

****1**.** sudo -i
(获取root权限，最前面会显示root@xxxx)

****2**.** bash <(curl -s -L https://git.io/v2ray.sh)

****4**.** 谷歌云防火墙规则添加 （位置在谷歌云/VPC网络/防火墙规则）

****** 点击“添加新规则”，添加出、入站规则：（其他无用规则可删掉）
****** 入站=Ingress，出站=Egress
****** Targets: All instances in the network
****** Source IPv4 Ranges: 0.0.0.0/0 
****** Protocols and ports: Allow all
----------------------------------------------
**2. 如何在各种设备上使用？**

各平台所用软件下载地址:

MAC - https://github.com/qinyuhang/ShadowsocksX-NG-R/releases (下载最新版)

Windows - https://github.com/shadowsocksrr/shadowsocksr-csharp/releases (下载最新版)

一定要新建一个文件夹因为它会生成几个文件，然后把4.0的拖入

双击运行-屏幕右下角小飞机右键-服务器-编辑服务器-服务器IP 服务器端口号 密码 加密 协议 混淆 这几项一个都不能错。MAC也一样

安卓SSR安装包 - https://github.com/shadowsocksrr/shadowsocksr-android/releases

----------------------------------------------
**3. 在Ubuntu上如何使用？**

sudo apt-get install git python-m2crypto libsodium23

cd Downloads

git clone https://github.com/shadowsocksrr/shadowsocksr.git

cd shadowsocksr

bash initcfg.sh

vi user-config.json （也可以在Downloads/shadowsocksr文件下双击打开user-config.json文件）

更新server, server port, local address, local port, password,
method, protocol, protocol_param, obfs, obfs_param, 

cd shadowsocks

sudo python local.py -c ..user-config.json -d start

出现以下信息的话，证明已经成功开启

IPv6 support
××××-××-×× ××:××:×× INFO     util.py:85 loading libcrypto from libcrypto.so.1.1
started

**火狐客户端设置**

Preferences/ Network Proxy/ Manual proxy configuration/ SOCKS Host: 127.0.0.1, Port: 1080/ SOCKS v5/ 勾选 Proxy DNS when using SOCKS v5/ OK

**Chrome客户端设置**

1. 下载SwitchyOmega插件
URL - https://github.com/FelisCatus/SwitchyOmega/releases
选择SwitchyOmega_Chromium.crx下载

2. 下载完成后，打开Chrome浏览器。将下载好的SwitchyOmega_Chromium.crx文件直接拖拽至谷歌浏览器

PROFILES/ proxy/ Proxy servers
Protocol: SOCKS5, Server: 127.0.0.1, Port: 1080

PROFILES/ auto switch/ Rule List Config
Rule List Format选择AutoProxy

----------------------------------------------
**Enjoy it!**