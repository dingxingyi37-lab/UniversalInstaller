# 通用安装器（UniversalInstaller）

通过 QQ 等应用分享软件时，朋友有时收到的不是一个能直接安装的 APK，而是一个 `.apkm`，或者 `base.apk` 加上几份拆分 APK。有些手机的系统安装器打不开 `.apkm`，单独点主 APK 也可能提示缺少组件。这款工具就是为了解决这两种情况。

## 下载

- [下载 Android 安装包](https://github.com/dingxingyi37-lab/UniversalInstaller/releases/download/v1.5/UniversalInstaller-v1.5.apk)
- [下载 1.5 完整工程源码](https://github.com/dingxingyi37-lab/UniversalInstaller/releases/download/v1.5/UniversalInstaller-v1.5-source.zip)
- [查看 1.5 发布说明](https://github.com/dingxingyi37-lab/UniversalInstaller/releases/tag/v1.5)

## 怎么用

- **收到 `.apkm` 或多个分包**：在通用安装器里导入 `.apkm`，或一起选中同一应用的主包和分包，然后选择「直接安装」。
- **想分享给朋友**：从系统分享菜单选择「通用安装器」，可以处理来源应用实际传入的安装文件。兼容的分包可合并成一个 APK 再转发；需要保留原始签名时，选择导出 APKS。

最低要求 Android 10。合并后的 APK 会重新签名，可能无法覆盖原版，部分应用也可能无法运行；文件缺失或手机版本不兼容时，安装器不能替代缺失的组件。iQOO 15 上已用测试样本验证 APKM 安装；小米 MIX 4 与 QQ 真实样本尚未完成验证。

## 问题反馈

欢迎发邮件至 [3107142393@qq.com](mailto:3107142393@qq.com)。请附手机型号、Android 版本、文件格式、操作步骤和报错。请勿发送有个人信息的原文件。

项目基于 [AntiSplit-M](https://github.com/AbdurazaaqMohammed/AntiSplit-M) 等开源组件，完整工程内保留了原许可、第三方说明和测试报告。
