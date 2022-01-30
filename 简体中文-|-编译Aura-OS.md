  首先，克隆 [我们魔改过的Cosmos](https://github.com/aura-systems/Cosmos) 以及下列的git库（可以在aura-systems里找到）,然后在Cosmos文件夹内运行"install-VS2019.bat"，之后等待其完成即可。

**注意**: 在编译Aura前你需要安装.NET Framework 4.8 Developer Pack  和.NET 5.0

需要的存储库 :

- Aura OS
- Common
- Cosmos
- IL2CPU
- XSharp

前置要求 :

- Visual Studio 2019
- .NET Core SDK 2.1 或者更高
- Inno Setup
- Visual Studio 2019 工作负载: Visual Studio 扩展开发；.Net Core 跨平台开发

  你需要将这些存储库放在一个文件夹内，如下图所示 :
![image](https://user-images.githubusercontent.com/5628290/50374613-0aebe600-05f1-11e9-823b-778b4e23bd33.png)

  在Cosmos文件夹内使用"install-vs2019.bat"来安装。

  现在，克隆[这个存储库](https://github.com/aura-systems/Aura-Operating-System) 之后进入Aura OS文件夹，运行Aura.sln

  首先，你需要先编译Aura_Plugs，编译之后才可继续编译Aura_OS。

  如果你收到了类似于 "A project with an Output type of Class Library cannot be started directly"的错误, 右击"Aura_OSBoot"，之后选择 "设置为启动项目", 现在就可以继续编译了！

  如果你收到了"MSB3202"错误，尝试复制".\IL2CPU\source\IL2CPU.Debug.Symbols.Net48\IL2CPU.Debug.Symbols.Net48.csproj"到".\IL2CPU\source\IL2CPU.Debug.Symbols\".

  如果你收到了像是 'project.json'或者是'NETSDK1005'的错误, 别担心，那是 Cosmos 的问题. 只需要一直尝试直到不再报错为止。