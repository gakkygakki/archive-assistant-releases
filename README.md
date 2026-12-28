# 聚合拾遗客户端下载

此仓库分发 Android、Windows、macOS 安装包与客户端更新清单。

[查看官方发布](https://github.com/gakkygakki/archive-assistant-releases/releases)

- [Windows x64 0.6.0 安装版和便携版](https://github.com/gakkygakki/archive-assistant-releases/releases/tag/desktop-v0.6.0)
- [macOS 0.4.0 下载](https://github.com/gakkygakki/archive-assistant-releases/releases/tag/desktop-v0.4.0)
- [Android 3.1.0 正式签名 APK](https://github.com/gakkygakki/archive-assistant-releases/releases/download/android-v3.1.0/archive-assistant-3.1.0-vc10.apk)

升级前请先完成旧版同步并备份重要资料。Android 可以覆盖升级。首次打开会迁移本地数据，请勿卸载旧版或在产生新数据后直接降级。

Windows 0.6.0 使用项目自签名证书，系统可能提示发布者不受信任。请从上面的官方发布页下载，并用 PowerShell 的 `Get-FileHash` 核对文件的 SHA-256。无需把该证书导入系统信任库。

| 文件 | SHA-256 |
| --- | --- |
| archive-assistant-3.1.0-vc10.apk | `948ae31d18176787cd5588416df0e9880a57b2880e0b78cd140bc2440128deee` |
| sansheng-liubu-desktop-Setup-0.6.0.exe | `9f8b56ed94719f582c45d0cc0168aa0f693c2e16d249b361b7b13d53e7288c37` |
| sansheng-liubu-desktop-Portable-0.6.0.exe | `219138b5fbebd059c9d9f37b098ee341fae365193f6e0276d8c929fcf92c2666` |
