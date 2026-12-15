# mini-A Tester — downloads

Test console for the mini-A PCB, for Windows and Linux (firmware bundled inside the app).

## ⬇ Download
**Download page: https://dev-eran-paytag.github.io/PCB-PayTag-Tester/**
or the latest release directly: [Releases → latest](https://github.com/dev-eran-paytag/PCB-PayTag-Tester/releases/latest)

### Windows
1. Download `mini_a_test_console-vX.Y.Z.exe` (Windows 10/11).
2. Connect the tester by USB.
3. Double-click the `.exe`. No install is needed.

If Windows SmartScreen says "Windows protected your PC", click **More info → Run anyway**
(the app is not code-signed yet).

### Linux (Ubuntu 24.04 or newer)
1. Download `mini_a_test_console-linux-vX.Y.Z`, `setup-linux.sh` and `99-mini-a-tester.rules` into one folder.
2. In a terminal in that folder, run once (asks for your password):
   ```
   sudo apt install python3-gi gir1.2-webkit2-4.1
   bash setup-linux.sh
   ```
3. Log out and back in. The setup adds you to the `dialout` group, and Linux applies a new group only at login.
4. Connect the tester by USB and start it:
   ```
   chmod +x mini_a_test_console-linux-vX.Y.Z
   ./mini_a_test_console-linux-vX.Y.Z
   ```

Always use the latest version. The version is shown in the app and written into every report.

---
Only stable, tested versions are published here, automatically, by the release build.

## 中文
**下载页面：https://dev-eran-paytag.github.io/PCB-PayTag-Tester/**
或直接下载最新版本：[Releases → latest](https://github.com/dev-eran-paytag/PCB-PayTag-Tester/releases/latest)

### Windows
1. 下载 `mini_a_test_console-vX.Y.Z.exe`（Windows 10/11）。
2. 用 USB 连接测试器。
3. 双击 `.exe` 运行，无需安装。

如果 Windows SmartScreen 提示“Windows 已保护你的电脑”，请点击 **更多信息 → 仍要运行**（本程序暂未进行代码签名）。

### Linux（Ubuntu 24.04 或更高版本）
1. 将 `mini_a_test_console-linux-vX.Y.Z`、`setup-linux.sh` 和 `99-mini-a-tester.rules` 下载到同一个文件夹。
2. 在该文件夹中打开终端，运行一次（会要求输入密码）：
   ```
   sudo apt install python3-gi gir1.2-webkit2-4.1
   bash setup-linux.sh
   ```
3. 注销并重新登录。安装脚本会将你加入 `dialout` 用户组，而 Linux 只在登录时应用新的用户组。
4. 用 USB 连接测试器并启动：
   ```
   chmod +x mini_a_test_console-linux-vX.Y.Z
   ./mini_a_test_console-linux-vX.Y.Z
   ```
请始终使用最新版本。版本号显示在程序中，并写入每份测试报告。
