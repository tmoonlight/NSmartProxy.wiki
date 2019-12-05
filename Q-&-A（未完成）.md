Q: 客户端(NSPClient)/服务端(NSPServer)Windows服务安装好了无法卸载，怎么办？

确保service.msc处于关闭状态，删除HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services中的NSPClient服务或者NSPServer服务。

Q: 多个域名需要映射到同一个端口上如何解决？

首先需要确保申请了独立的域名，先将多个域名映射到服务端，然后选择一下方案之一：
1. 如果服务端上已经有IIS或者Nginx对外服务了，可以使用IIS的ARR或者Nginx的proxy_pass来通过绑定主机头的方式
2. 将节点更改为“HTTP”模式，绑定相应的域名

Q：对外端口发生变化是怎么回事？

端口被占用了