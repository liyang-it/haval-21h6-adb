# 第二代哈弗h6(20/21非三代和国潮版)ADB安装软件

## 1、先下载好需要的app(高德地图、嘟嘟桌面等)

将下载好的app安装包放到 U盘，因为如果u盘文件太多 新手会找不到是哪个文件

[整理好的APP安装包下载](https://www.123pan.com/s/j8L5Vv-JlfzH.html)



U盘启动车机Wifi ADB脚本重点！！！

把wifiadb脚本文件一起放到u盘里面，u盘插入到车机，车机会自动检测`.sh` script脚本文件并且自动执行，这样自动打开车机 wifi adb功能

文件： `yfautorun.sh`

```sh
#!/bin/sh
#开启网络端口5555
iptables -A INPUT -p tcp --dport  5555 -j ACCEPT

#开启adb端口5555
setprop service.adb.tcp.port 5555
stop adbd
start adbd
```

文件：`yfautorun.md5`

```sh
+-~xq~,-y,x//,{z-|p|{/{++/-+++|}
```

u盘里面有这两个文件，就可以打开wifi adb了



这是我的U盘文件



## 2、下载 ADB工具

没有电脑的推荐使用 甲壳虫ADB助手，更简单，将u盘插入到车机，甲壳虫直接连接 `192.168.43.1` 就可以操作车机了



[ADB工具下载](https://www.123pan.com/s/j8L5Vv-BlfzH.html)



ADB配置:

1、将 `platform-tools` ADB工具解压到 电脑当中，任意路径都可以

![image-20240201142221955](C:\Users\19228\Desktop\adb\static\images\image-20240201142221955.png)

2、打开 系统环境变量设置

增加`用户变量`：

![image-20240201142341564](C:\Users\19228\Desktop\adb\static\images\image-20240201142341564.png)

变量名：`NDROID`

变量值：`platform-tools`

![image-20240201142402548](C:\Users\19228\Desktop\adb\static\images\image-20240201142402548.png)



修改`系统变量`

找到`Path`系统变量增加下面两行内容

1. `%ANDROID%`
2. `E:\platform-tools\platform-tools` 这个是你ADB具体解压的路径，看我最上面adb的路径

![image-20240201142617009](C:\Users\19228\Desktop\adb\static\images\image-20240201142617009.png)


![image-20240201142759515](C:\Users\19228\Desktop\adb\static\images\image-20240201142759515.png)



测试ADB是否正常，使用 管理员身份运行CMD终端

![image-20240201143027811](C:\Users\19228\Desktop\adb\static\images\image-20240201143027811.png)

输入 `adb` 查看路径是否正确

![image-20240201143105488](C:\Users\19228\Desktop\adb\static\images\image-20240201143105488.png)

## 3、连接车机

将U盘插入到车机

车机打开WIFI热点，使用笔记本连接车机的WIFI热点

笔记本检查是否能正常访问车机

cmd终端输入：

`192.168.43.1` 是车机的IP地址，`ping` 命令主要用于测试 IP是否能访问

```bash
ping 192.168.43.1
```



接下来才是正文，使用ADB连接车机

adb连接命令：

```bash
adb connect 192.168.43.1
```

如果出现 `XXXX  successfully 192.168.43.1 `  或者 `connected to 192.168.43.1:5555` 则表示连接成功了

如果出现 `fail 192.168.43.1`,  或者`目标拒绝了连接` 那么就是ADB配置有问题，ADB需要要在管理员权限下运行

如果终端确实是 管理员身份运行的，连接还是失败，那就把  `platform-tools` ADB工具重新解到 `C:\Users\administrator` 这个路径，这个路径是当前windows登录的账户路径 `administrator`并不是固定的，取决于你电脑账户名称

例如我的账户路径 

![image-20240201143832445](C:\Users\19228\Desktop\adb\static\images\image-20240201143832445.png)

![image-20240201143843770](C:\Users\19228\Desktop\adb\static\images\image-20240201143843770.png)

我已经把 `platform-tools`下的所有内容全部复制到了 账户路径下

![image-20240201143937219](C:\Users\19228\Desktop\adb\static\images\image-20240201143937219.png)

 路径更换掉了，环境变量依然也要更换，更换为账户路径， 这个时候 ADB应该是正常了，如果还是连接不了，换一个adb工具版本，[adb工具官方下载](https://developer.android.com/tools/releases/platform-tools?hl=zh-cn)

![image-20240201144030409](C:\Users\19228\Desktop\adb\static\images\image-20240201144030409.png)



假设现在已经成功连接车机了

![image-20240201144352663](C:\Users\19228\Desktop\adb\static\images\image-20240201144352663.png)

获取最高权限，并且可写入文件，输入命令

`adb root` adb获取root最高权限

`adb remount` 命令用于重新挂载 Android 设备的文件系统，使文件系统变为可写。默认情况下，Android 设备的系统分区通常是只读的，以确保系统的完整性和安全性, 执行这个命令需要要先获取 root

进入到车机设备终端,输入命令

`adb shell`

![image-20240201144943617](C:\Users\19228\Desktop\adb\static\images\image-20240201144943617.png)

进入到终端之后可以输入 

`df` 查看当前目录以及文件列表

`cd test` 进入test目录

`exit` 是退出设备终端

`adb reboot` 是重启车机设备

这些命令都是 Linux命令，因为安卓系统底层就是 Linux，如果你会Linux那么操作起来更简单



进入到设备终端，删除系统一些自带文件

> 这一步可以不需要！！！不删除也可以，千万不要删错东西了，因为adb当前是root最高权限, 一旦删除就无法回退了，如果删除的是系统重要文件，车机就废掉了！！！！这个一定要注意

![image-20240201145139165](C:\Users\19228\Desktop\adb\static\images\image-20240201145139165.png)



进入U盘路径

输入 `df` 查看当前所有目录，找到U盘路径(可以根据你的U盘大小来判断是哪个)

我的U盘大小是32G的，输入 `df` 看到 有一个目录`/mnt/media_rw/3AEE-7CE1` 28g比较大的目录，那么这个就是u盘路径

![image-20240201145857340](C:\Users\19228\Desktop\adb\static\images\image-20240201145857340.png)



输入 `cd /mnt/media_rw/3AEE-7CE1`进入 U盘路径

因为我的u盘只有app安装包，没有其他文件，我就直接安装软件了

![image-20240201150023664](C:\Users\19228\Desktop\adb\static\images\image-20240201150023664.png)

例如 安装 `gaode.apk` (高德地图)

输出命令：`pm install -r -d /mnt/media_rw/3AEE-7CE1/gaode.apk` 这个命令的意思是 安装`/mnt/media_rw/3AEE-7CE1`（u盘下的） gaode.apk文件

安装软件就完成了，其他软件安装方法都是一样的























