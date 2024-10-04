# cfw-modifykernel
本仓库介绍的是clash for windows修改内核的方法，仅做参考，但是整体使用太过麻烦，而且依赖clash verge rev ，所以不建议使用。参考链接如下：
[参考链接](https://blog.leginn.top/archives/Cfw_Hhm.html)

## 关于内核
首先下载clash内核，也就是我们所说的mi­homo，这里可以直接点击下面的链接： [mihomo仓库链接](https://github.com/MetaCubeX/mihomo/releases)，选择`mihomo-windows-amd64-compatible`下载，仓库里给出了目前最新的v18.8版本，这里可以选择最新版本。

## 替换
打开CFW安装目录的`resources\static\files\win\x64`，将默认的`clash-win64.exe`备份，这个是默认的`Clash Premium`内核，这里我重命名为`clash-win64_old.exe`，将第一步解压的mihomo内核程序复制进来， 并重命名为`clash-win64.exe`，这样就替换完毕了。

重新打开CFW，Clash内核这显示`UnKnown`就是替换成功。

## 解决无法连接到核心
上一步可能出现无法连接到核心的错误，这里解决一下，如果没错就继续下一步。

1. 退出CFW，打开自带的文件资源管理器，在地址栏输入 `%USERPROFILE%/.config/mihomo` 进入文件夹
2. 进入文件夹后返回上一层，然后把 `mihomo` 文件夹删除掉
3. 打开 `powershell` ，执行以下命令，执行完成后会提示 创建的符号链接
```cmd
cmd /c mklink /d "%USERPROFILE%\.config\mihomo" "%USERPROFILE%\.config\clash"
```
4. 重新打开CFW，Clash内核这显示 UnKnown
## 关于订阅的问题
这里我目前没有解决，而是采用的是`clash verge rev`订阅后复制过来的方法。