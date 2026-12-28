# 知页安装包下载

本仓库只发布知页复习软件的安装包，不包含源代码。下载不需要 GitHub 账号。

## 作者声明

知页由任君言制作并维护，抖音号 91494020253。

- 官方下载网站：https://wa366.github.io/zhiye-download/
- 源码仓库：https://github.com/Wa366/zhiye
- 下载仓库：https://github.com/Wa366/zhiye-download

请优先通过官方下载网站获取安装包和版本更新。

## 直接下载

| 平台 | 文件 | 大小 | 下载 |
| --- | --- | --- | --- |
| Android 7.0+（64 位 ARM） | zhiye-android.apk | 约 47.5 MB | [下载安卓版](https://github.com/Wa366/zhiye-download/releases/latest/download/zhiye-android.apk) |
| Windows（64 位）安装版 | zhiye-windows-setup.exe | 约 43.9 MB | [下载安装版](https://github.com/Wa366/zhiye-download/releases/latest/download/zhiye-windows-setup.exe) |
| Windows（64 位）免安装版 | zhiye-windows-portable.zip | 约 54.7 MB | [下载免安装版](https://github.com/Wa366/zhiye-download/releases/latest/download/zhiye-windows-portable.zip) |

也可以访问下载页：https://wa366.github.io/zhiye-download/ ，它会按当前系统优先标出对应的安装包，适合直接分享给不使用 GitHub 的人。

## 安装提示

- **安卓版**：当前只提供 64 位 ARM（arm64-v8a）版本，支持 Android 7.0 及以上。如果系统提示不允许安装未知应用，请按提示为当前浏览器或文件管理器开启权限。资料保存在应用私有目录；卸载应用或在系统设置中清除数据会删除应用内资料，升级时请直接覆盖安装。
- **Windows 安装版**：按向导完成安装，默认安装到 %LOCALAPPDATA%\Programs\Zhiye。安装包和程序没有数字签名；如果 SmartScreen 提示“Windows 已保护你的电脑”，请先核对文件来源与版本说明中的校验值，再决定是否点击“更多信息”并继续。
- **Windows 免安装版**：解压整个压缩包后运行 知页\知页.exe，请保留 _internal 等所有文件，不要只复制 exe。数据默认保存在 %LOCALAPPDATA%\Zhiye。
- 资料、批注、题目、对话和 API Key 保存在本机。使用翻译、AI 出题、联网搜题和情景对话时需要联网，并在软件内填写自己的 API Key；阅读、批注、签批、本地挖空出题和题库作答可以离线使用。

## 版本说明与校验值

每次发布都会在本仓库的 [Releases](https://github.com/Wa366/zhiye-download/releases) 中提供版本说明、各安装包的 SHA256 校验值和更新提示。

下载按钮使用 releases/latest/download/ 固定链接；以后发布新版本时，只要上传同名附件，下载链接和下载页无需修改。
