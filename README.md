# 聚合拾遗客户端下载

此仓库分发 Android、Windows、macOS 安装包与客户端更新清单。

[查看官方发布](https://github.com/gakkygakki/archive-assistant-releases/releases)

- [Windows x64 0.7.0 安装版和便携版](https://github.com/gakkygakki/archive-assistant-releases/releases/tag/desktop-v0.7.0)
- [macOS 0.4.0 下载](https://github.com/gakkygakki/archive-assistant-releases/releases/tag/desktop-v0.4.0)
- [Android 3.2.0 正式签名 APK](https://github.com/gakkygakki/archive-assistant-releases/releases/download/android-v3.2.0/archive-assistant-3.2.0-vc11.apk)

新增个人和小组投递码管理。旧码可以继续投递，保存了原文的用户可以验证补存，之后可随时查看和复制。建议为每个脚本单独建码，分别管理用量和权限。

升级前请先完成旧版同步并备份重要资料。Android 可以覆盖升级。首次打开会迁移本地数据，请勿卸载旧版或在产生新数据后直接降级。

Windows 0.7.0 使用项目自签名证书，系统可能提示发布者不受信任。请从上面的官方发布页下载，并用 PowerShell 的 `Get-FileHash` 核对文件的 SHA-256。无需把该证书导入系统信任库。

| 文件 | SHA-256 |
| --- | --- |
| archive-assistant-3.2.0-vc11.apk | `a1b08c1a01de8fce59de957d85eaab88bd68bf3e34b3dd56ccb70a559c549440` |
| sansheng-liubu-desktop-Setup-0.7.0.exe | `d21ad40859babf52fd4a43aa0814dcf04fb677404bbcf076cf7283f9732ba9b2` |
| sansheng-liubu-desktop-Portable-0.7.0.exe | `97af2f6147a1cdbdd4295a66d1834a9476ad94a0e82a73182052f01442beadc3` |
