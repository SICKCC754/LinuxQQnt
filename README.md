# LinuxQQnt archive

面向 QSICK Linux 侧的 Linux QQ 客户端归档与说明。

当前归档目标版本：

```text
Linux QQ 3.2.34-53644 (amd64 / x86_64)
```

### 来源说明

这不是腾讯发布的原始 deb 文件。腾讯 3.2.34 的原始下载地址已经失效：

```text
https://qqdl.gtimg.cn/qqfile/QQNT/9.9.36/beta/9ee04bef/linuxqq_3.2.34-53644_amd64.deb
```

本包从 NapCat Docker 容器中已安装的官方 3.2.34 文件树重新打包：

```text
/opt/QQ/qq                         204,344,328 bytes
/opt/QQ/resources/app/wrapper.node 152,017,008 bytes
/usr/bin/qq -> /opt/QQ/qq
/usr/share/applications/qq.desktop
/usr/share/icons/hicolor/512x512/apps/qq.png
```

## 许可

QQ 客户端文件版权归腾讯所有。本仓库只提供归档说明和用于兼容性测试的
安装包，不包含腾讯的源代码，也不对第三方再分发作任何授权声明。
