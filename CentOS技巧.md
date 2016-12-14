# CentOS技巧

* [CentOS6关闭ipv6](#CentOS6关闭ipv6)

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

## CentOS 7禁用IPV6 

**最根本的解决方法：修改grub，在引导时就不加载IPV6模块**

    # vi /rtc/default/grub
    
    GRUB_CMDLINE_LINUX="ipv6.disable-1 ..."
    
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

