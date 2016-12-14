# CentOS技巧

* [CentOS6关闭ipv6](#CentOS6关闭ipv6)

* [CentOS7禁用IPV6](#CentOS7禁用IPV6)

* [CentOS7更改网卡名到以前的eth0](#CentOS7更改网卡名到以前的eth0)

* [配置DHCP](#配置DHCP)

* [转换乱码中文文件名](#转换乱码中文文件名)

* [iptables端口转发](iptables端口转发)

---

## CentOS6关闭ipv6

1. 查看系统是否开启ipv6
    
    a）通过网卡属性查看
    
    命令：ifconfig
    
    注释：有 “inet6 addr: ...” 的表示开启了ipv6功能
    
    b）通过内核模块加载信息查看
    
    命令：lsmod | grep ipv6

1. ipv6关闭方法
    
    在/etc/modprobe.d/dist.conf结尾添加
    
    alias net-pf-10 off
    
    alias ipv6 off

1. ipv6开启方法
    
    a） 首先输入b）注释掉/etc/modprobe.d/dist.conf中
    
    alias net-pf-10 off
    
    alias ipv6 off
    
    看一下ipv6是否关闭：ifconfig
    
    c）添加ipv6模块：modprobe ipv6（不用重启）

---

## CentOS7禁用IPV6 

**最根本的解决方法：修改grub，在引导时就不加载IPV6模块**

    # vi /rtc/default/grub
    
    GRUB_CMDLINE_LINUX="ipv6.disable=1 ..."
    
    # grub2-mkconfig -o /boot/grub2/grub.cfg

**验证IPV6是否关闭**

1. 通过命令：

Check to see if you’re installation is currently set up for IPv6:

    # cat /proc/sys/net/ipv6/conf/all/disable_ipv6

If the output is 0, IPv6 is enabled.

If the output is 1, IPv6 is already disabled.

**禁用IPV6的操作步骤**

Step 1: add this rule in /etc/sysctl.conf : net.ipv6.conf.all.disable_ipv6=1

Step 2: add this rule in /etc/sysconfig/network: NETWORKING_IPV6=no

Step 3: add this setting for each nic X (X is the corresponding number for each nic) in /etc/sysconfig/network-scripts/ifcfg-ethX: IPV6INIT=no

Step 4: disable the ip6tables service : chkconfig ip6tables off

Step 5: Reload the sysctl configuration:

    # sysctl -p
    or
    # reboot

注意：禁用IPV6后，可能会导致某些服务无法启动,比如VSFTP，对于VSFTP，需要修改/etc/vsftpd/vsftpd.conf文件中的listen和listen_ipv6两个选项：

    listen=YES
    listen_ipv6=NO

---

## CentOS7更改网卡名到以前的eth0

    # vim /etc/default/grub
    #在GRUB_CMDLINE_LINUX的最后，加上 net.ifnames=0 biosdevname=0 的参数
    GRUB_CMDLINE_LINUX=”rd.lvm.lv=rootvg/usrlv rd.lvm.lv=rootvg/swaplv crashkernel=auto vconsole.keymap=us rd.lvm.lv=rootvg/rootlv vconsole.font=latarcyrheb-sun16 rhgb quiet net.ifnames=0 biosdevname=0”
    
    # grub2-mkconfig -o /boot/grub2/grub.cfg
    # mv /etc/sysconfig/network-scripts/ifcfg-enxxxx /etc/sysconfig/network-scripts/ifcfg-eth0
    # reboot

---

## 配置DHCP

    # 查询机器名是否可用
    # nslookup uniquehostname
    
    # 设置机器名
    # echo "HOSTNAME=uniquehostname" >> /etc/sysconfig/network
    
    # 设置DHCP机器名
    # echo "DHCP_HOSTNAME=uniquehostname" >> /etc/sysconfig/network-scripts/ifcfg-eth0

---

## 转换乱码中文文件名

    # export LANG=zh_CN.GBK
    # convmv -f gbk -t utf-8 ...

---

## iptables端口转发

    # vi /etc/sysctl.conf
    # net.ipv4.ip_forward = 1
    # sysctl -p
    
    # iptables -t nat -A PREROUTING -p tcp --dport 外部端口 -j DNAT --to-destination 内部IP:内部端口
    # iptables -t nat -A POSTROUTING -p tcp -s 内部IP --sport 内部端口 -j SNAT --to-source 外部IP:外部端口
