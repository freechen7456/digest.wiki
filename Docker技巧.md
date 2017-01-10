# Docker技巧

* [从容器内访问外部服务器](#从容器内访问外部服务器)

---

## 从容器内访问外部服务器

修改防火墙，允许网络接口docker0访问网络

    # iptables -I INPUT 3 -i docker0 -j ACCEPT

来自: http://stackoverflow.com/questions/31324981/how-to-access-host-port-from-docker-container