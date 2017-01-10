# Docker技巧

* [从容器内访问外部服务器](#从容器内访问外部服务器)

* [CentOS 6配置代理](CentOS技巧#centos-6配置docker代理)

* [CentOS 7配置代理](CentOS技巧#centos-7配置docker代理)

---

## 从容器内访问外部服务器

修改防火墙，允许从接口docker0访问网络

    # iptables -I INPUT 3 -i docker0 -j ACCEPT

_※ **3**是防火墙编号。因为防火墙规则是有序的，所以需要选择适当编号确保此规则能够生效。_

http://stackoverflow.com/questions/31324981/how-to-access-host-port-from-docker-container