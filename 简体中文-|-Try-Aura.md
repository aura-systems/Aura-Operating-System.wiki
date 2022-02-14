下载 VMWare, 安装，运行。

点击 "创建新的虚拟机", 从[这里](https://github.com/aura-systems/Aura-Operating-System/releases)下载并选择Aura最后一个发布版的镜像，之后点击 "下一步"。

之后选择在客户机操作系统中选择“其他”，然后在“版本”内也选择“其他”，如图所示：

![图片](https://user-images.githubusercontent.com/58651976/153785657-2cafa058-1851-4f6b-9324-e97285198b96.png)

再次点击下一步，选择"将虚拟磁盘存储为单个文件"，之后选择"完成"。如图所示：

![图片](https://user-images.githubusercontent.com/58651976/153785547-f5e9f5a8-6ccd-43de-9a33-064d5fa6dca4.png)



VFS系统并不会工作，所以访问"C:\Users\<你的用户名>\Documents\Virtual Machines\其他"，之后用[这个文件](https://github.com/aura-systems/Cosmos/blob/master/build/VMWare/Workstation/Filesystem.vmdk)替换"其他.vmdk".

现在你可以选择刚刚创建的虚拟机，然后点击"启动虚拟机"了。