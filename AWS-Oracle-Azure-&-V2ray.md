# Azure:
1. 视频教程 - https://www.youtube.com/watch?v=u31xu0w6dEs&list=PL3qenf1lnYGUiwT9BPAtDR0PxtLsze3yL&index=2
1. 操作步骤：
   1. 主页/虚拟机/创建/Azure虚拟机:资源组，虚拟机名称，区域，映像，大小-Standard_B1s-1 vcpu、1GiB 内存，密码，选择入站端口-勾选HTTP(80)&HTTP(443)/查看+创建/创建
   1. 转到资源/复制公共 IP 地址、点击公共 IP 地址改为静态；
   1. 网络-入站端口规则/添加入站端口规则/目标端口范围*;优先级100/添加；出站端口规则/添加出站端口规则/目标端口范围*;优先级100/添加
1. Xshell连接SSH: New/Name,Host:复制公共 IP 地址/PW

# AWS:
1. 创建实例/链接SSH/添加安全组
1. 视频教程 - https://www.youtube.com/watch?v=IsHKgRj6aY4&list=PL3qenf1lnYGUiwT9BPAtDR0PxtLsze3yL&index=3

# Oracle:
1. 创建Instance - 视频教程：https://www.youtube.com/watch?v=E3z-T7d2jEI&list=PL3qenf1lnYGUiwT9BPAtDR0PxtLsze3yL&index=4
1. Putty连接SSH - 视频教程：https://www.youtube.com/watch?v=mZiyH-ibyNM&list=PL3qenf1lnYGUiwT9BPAtDR0PxtLsze3yL&index=6
1. 搭建VPS
1. 回到Oracle Cloud添加出入站规则：Instance details/Virtual cloud network/Security Lists/Security Rules/Ingress (and Egress) Rule/Source CIDR: 0.0.0.0/0  / Destination Port Range: 必填

# SSH端脚本：
1. sudo -i
1. bash <(curl -s -L https://git.io/v2ray.sh)
1. Reality脚本安装：
   1. wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh" && chmod 700 /root/install.sh && /root/install.sh
   1. 2/1/7/一路回车/ 

   1. WARP分流 - 调取命令：vasma / 11/1/2/ openai.com,netflix.com

# Q&A

1. 若V2ray连接服务器后无法上网，建议时间同步服务器NTP改为：ntp1.aliyun.com~ntp7.aliyun.com任选一个即可。
   右下角Adjust Date and Time/ Additional Clocks/ Internet Time/ Change Setting/ Server: ntp1.aliyun.com/ update now/ OK
2. 常用安卓客户端：V2rayNG, Kitsunebi, Surfboard