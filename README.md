# LinuxQQnt archive

面向 QSICK Linux 侧的 Linux QQ 客户端归档与说明。

当前归档目标版本：

```text
Linux QQ 3.2.34-53644 (amd64 / x86_64)
```

## 为什么固定 3.2.34

QSICK 的 Linux inithook 使用 NapCat `napi2native.json` 中的 3.2.34-53644
偏移：

```text
send = 6E5AB20
recv = 3A12CD0
```

该组合已经在本地 Arch Linux 上完成真实登录和群文件二进制下载验证：

```text
send buffer len=60
recv rsp len=1019
OIDB 0x6D6_2 返回有效下载 URL
```

3.2.32 会被 QQ 服务端以“请下载最新版”拒绝；3.2.34 是当前已验证可用
的客户端基线。

## 安装包

归档文件：

```text
linuxqq_3.2.34-53644_amd64_repacked.deb
```

```text
大小：207,532,018 字节
SHA256：5d5e383b74e8ad348a9dedafc482cc8c3d41f993626e613ba186452662787a19
架构：amd64
版本：3.2.34-53644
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

因此它没有腾讯原始 deb 的签名，包内文件内容和版本与容器中安装的
3.2.34 一致。若需要原始发布包，应优先从仍有存档的镜像获取，并与上面的
文件树和 `wrapper.node` 大小核对。

## 安装

Debian / Ubuntu / Arch 的 dpkg 环境：

```bash
sudo dpkg -i linuxqq_3.2.34-53644_amd64_repacked.deb
sudo apt -f install   # 如有依赖缺失
```

安装后会得到：

```text
/opt/QQ/qq
/usr/bin/qq
```

只解包检查（不安装）：

```bash
dpkg-deb -x linuxqq_3.2.34-53644_amd64_repacked.deb ./linuxqq-3.2.34
```

## 给 QSICK 使用

QSICK 的 Linux 客户端目录需要包含 `qq` 和 `resources/app/wrapper.node`。
可以从 deb 解包后指向 `/opt/QQ`，或使用 QSICK 的准备工具：

```bash
python3 tools/prepare_linux_qq.py \
  --source /opt/QQ \
  --dest headlessClient/LinuxQQ \
  --force
```

随后设置：

```bash
export QSICK_LINUX_QQ_ROOT="$PWD/headlessClient/LinuxQQ"
```

## 当前获取方式

- 本仓库只保留此 README 和说明，deb 通过 `.gitignore` 排除，避免仓库膨胀。
- 需要时从已保存的 deb、NapCat Docker 镜像的 `/opt/QQ`，或下述官方
  下载页获取对应版本。
- QQ 官方 Linux 页面是 SPA，实际下载配置来自：

  ```text
  https://qq-web.cdn-go.cn/im.qq.com_new/latest/rainbow/pcConfig.json
  ```

  该 feed 会随版本变化，3.2.34 属于历史版本，feed 通常只给最新版。

## 版本与偏移

当前已收录的 Linux inithook 偏移：

```text
3.2.32-52194: send=6C45D20  recv=393DE00
3.2.34-53644: send=6E5AB20  recv=3A12CD0
```

偏移来源为 NapCat `packages/napcat-core/external/napi2native.json`，不是
`packet.json` 的 packet-hook 偏移。

## 许可

QQ 客户端文件版权归腾讯所有。本仓库只提供归档说明和用于兼容性测试的
安装包，不包含腾讯的源代码，也不对第三方再分发作任何授权声明。
