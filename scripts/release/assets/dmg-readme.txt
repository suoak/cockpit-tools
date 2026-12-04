SC-Cockpit Tools 安装与常见问题
================================================================

一、安装
----------------------------------------------------------------
1. 把 SC-Cockpit Tools 拖到窗口右侧的“Applications（应用程序）”文件夹。
2. 在“启动台”或“应用程序”文件夹中打开 SC-Cockpit Tools。
3. 首次打开可能显示“从互联网下载，是否打开”的正常确认。

二、未签名提示修复（macOS）
----------------------------------------------------------------
本个人版暂未接入 Apple Developer ID 签名和公证，如提示“应用已损坏”或无法验证开发者：
1. 打开终端执行：
   sudo xattr -rd com.apple.quarantine "/Applications/SC-Cockpit Tools.app"
2. 或在“系统设置 -> 隐私与安全性”中点击“仍要打开”。
3. 安装包请从发布页下载并核对 SHA256SUMS.txt：
   https://github.com/suoak/cockpit-tools/releases


SC-Cockpit Tools - install and troubleshooting
================================================================

1. Install
----------------------------------------------------------------
1. Drag SC-Cockpit Tools into the Applications folder on the right.
2. Open SC-Cockpit Tools from Launchpad or the Applications folder.
3. A normal first-launch confirmation about an Internet download may appear.

2. Unsigned build troubleshooting (macOS)
----------------------------------------------------------------
This personal fork build is not signed or notarized with an Apple Developer ID.
If macOS reports that the app is damaged or from an unidentified developer:
1. Open Terminal and run:
   sudo xattr -rd com.apple.quarantine "/Applications/SC-Cockpit Tools.app"
2. Or go to System Settings -> Privacy & Security and click "Open Anyway".
3. Download releases and verify SHA256SUMS.txt from:
   https://github.com/suoak/cockpit-tools/releases
