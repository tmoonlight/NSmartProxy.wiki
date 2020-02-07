1. **开启Windows远程桌面服务**

   首先打开桌面**“计算机”**图标，右键属性打开计算机属性菜单，如下图

   ![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/5.jpg?Expires=1581045678&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=snBf4y75grrcCsTy0sH3%2BilaY%2Bo%3D)

2. 
      打开计算机属性***（控制面板----系统和安全---系统选项）***找到左侧的“远程设置”功能，如图

     ![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/3.jpg?Expires=1581045736&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=i1AX%2FAGym%2BHH4wicQJipmNReMN0%3D)

3. 
      出现的**“系统属性**”菜单中，找到“远程‘选项卡，其中下方的“远程桌面”选项，选择其中一个（注意 远程协助和远程桌!面是不同的功能哈）
[无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/2.jpg?Expires=1581045784&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=9LLK5BhC3HDkGvE8ztawa8PKlZY%3D)
​     

4. 

       选择允许其他计算机远程到此电脑之后，点击“选择用户”---添加一个可以远程到本计算机的用户（建议选择管理员用户，这样远程操作进去权限比较多）

   ![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/6.jpg?Expires=1581045807&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=flHoauMoXtl6fu5bHrO3CbNSgVE%3D)

5. 
       添加好之后，再次点击打开“选择用户”可以查看当前添加到**“远程桌面组**”的用户成员（删除的话，同样选择其中的用户，点击下方的删除即可）

     [![Win7系统怎么开启远程桌面？Win7远程桌面怎么用](Z:%5C9900%E6%8A%80%E6%9C%AF%E5%8D%9A%E5%AE%A2%E5%BA%95%E7%A8%BF%5Cnsp+windows%5CWin7mstsc3.assets%5Ce850352ac65c10384f74b840b0119313b07e892d.jpg)](http://jingyan.baidu.com/album/63f23628177e6d0209ab3d60.html?picindex=6)

6. 
     **远程桌面身份验证选择**

     远程桌面下方有2个选项***“允许允许任意版本远程桌面的计算机连接（较不安全）”\***选择这项，可以让低版本的windows如 windowsXP windows2000也可以连接这台电脑

     ![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/2.jpg?Expires=1581045863&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=G535qqjQPmiEeU7R7niEXQ1vyLs%3D)

7. **配置客户端，并且注册成服务**

下载[nsp客户端](https://github.com/tmoonlight/NSmartProxy/releases/download/v1.2_final4/nspclient_winform_v1.2_final4.zip)，打开安装目录下的appsettings.json文件，配置服务地址，映射地址和端口：<br />

```

    {
      "ProviderWebPort": 12309,         
      "ProviderAddress": "2017studio.imwork.net",   //nsp官方服务器地址，也可可以改成自己的服务器

      //反向代理客户端列表
      "Clients": [
        {//mstsc远程控制服务
          "IP": "127.0.0.1",           //反向代理机器的ip
          "TargetServicePort": "3389",  //反向代理服务的端口
          "ConsumerPort":"3389"        //外网访问端口，如被占用，则会从20000开始按顺序分配端口
        }
      ]
    }
```
配置好后，可以将其[注册为后台服务](https://github.com/tmoonlight/NSmartProxy/blob/master/README.md#%E6%B3%A8%E5%86%8C%E4%B8%BA%E5%90%8E%E5%8F%B0%E6%9C%8D%E5%8A%A1)，以便在操作系统中常驻运行：

![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/9.png?Expires=1581051500&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=cf8t22b2ZylmrLgFqMmwO2LjNOI%3D)
8. 

     **远程桌面连接**

       开启远程桌面之后，如果需要远程可以通过windows自带的远程桌面连接工具。 开始运行-输入 mstsc 或者到开始菜单---附件通信里面去打开 远程桌面工具。

     ![无法预览](http://2017studio.oss-cn-beijing.aliyuncs.com/nsp/1.jpg?Expires=1581051693&OSSAccessKeyId=LTAI4FjiEtwv1aNa2JPNCrGS&Signature=YtxEe6by28UmREgS2zyLRi9W0kA%3D)