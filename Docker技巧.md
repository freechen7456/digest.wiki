# Docker技巧

* [从容器内访问外部服务器](#从容器内访问外部服务器)

* [CentOS 6配置代理](CentOS%E6%8A%80%E5%B7%A7#centos-6%E9%85%8D%E7%BD%AEdocker%E4%BB%A3%E7%90%86)

* [CentOS 7配置代理](CentOS%E6%8A%80%E5%B7%A7#centos-7%E9%85%8D%E7%BD%AEdocker%E4%BB%A3%E7%90%86)

---

## 从容器内访问外部服务器

修改防火墙，允许网络接口docker0访问网络

    # iptables -I INPUT 3 -i docker0 -j ACCEPT

来自: http://stackoverflow.com/questions/31324981/how-to-access-host-port-from-docker-container