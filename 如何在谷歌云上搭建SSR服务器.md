进入谷歌云平台GCP: Google Cloud Platform - https://console.cloud.google.com

创建VM实例時使用Debian GNU/Linux 9 (stretch)

****1**.** sudo -i
(获取root权限，最前面会显示root@xxxx)

****2**.** wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh && chmod +x shadowsocksR.sh

****3.**** ./shadowsocksR.sh

输入shadowsocks密码

输入端口号

其他一路回车（也可自行选择混淆协议）

在最后出现红底数据以后

**4.** 谷歌云防火墙规则添加 （位置在谷歌云 VPC网络-防火墙规则）

点击添加新规则，然后按照一下这个设置好。这样 SSR 设置任何端口都可以使用。并且后续不需要再来防火墙规则做设置了。

<img alt="2018-03-28 12 52 20" width="491" src="https://user-images.githubusercontent.com/34980980/38017949-234a1e70-32a6-11e8-823f-9242466d87b7.png">
