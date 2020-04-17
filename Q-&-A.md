**Q：linux服务器每隔二十分钟到一个小时都会自动断开是怎么回事？**

**Q: 客户端(NSPClient)/服务端(NSPServer)Windows服务安装好了无法卸载，怎么办？**

A: 确保service.msc窗口处于关闭状态，删除HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services中的NSPClient服务或者NSPServer服务。

**Q: 多个域名需要映射到同一个端口上如何解决？**

A: 首先需要确保申请了独立的域名，先将多个域名映射到服务端，然后选择一下方案之一：
1. 如果服务端上已经有IIS或者Nginx对外服务了，可以使用IIS的ARR或者Nginx的proxy_pass来通过绑定主机头的方式
2. 将节点更改为“HTTP”模式，绑定相应的域名

**Q：对外端口发生变化是怎么回事？**

A: 端口可能是被其他用户占用了，可以先在客户端设置好consumerPort，然后在服务端的用户->使用“端口绑定”，然后绑定相应端口到您自己的端口确保它不被其他用户使用。
