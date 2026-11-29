# eScriptorium Studio v1.10

## English

### Reliability and display

- Docker installer downloads now use the same .NET, Python/OpenSSL and curl
  fallback chain as the OCR installers.
- WSL 2 is checked, installed and updated automatically. If Windows requires a
  restart, a one-time RunOnce entry resumes installation after sign-in.
- The installer starts the Docker Desktop service and switches to Linux
  containers automatically.
- Compose failures are retried without deleting Docker volumes. Diagnostics are
  added to `studio.log`.
- Microsoft Edge WebView2 Runtime is detected and installed automatically. The
  embedded mirror uses GPU compatibility mode to avoid blank pages on some
  laptops and virtual desktops.
- Expanded Unicode font fallback and DPI-aware table row/header scaling improve
  mixed Chinese, English, Dutch, diacritic and long-s display.
- Word documents now use portable Arial/Microsoft YaHei fonts.

### Unavoidable Windows requirements

- A one-time Windows UAC approval is required for machine-wide WSL/Docker
  installation.
- Docker's subscription terms must be confirmed once.
- Windows may require one reboot after enabling WSL 2.
- ARM Windows and devices without hardware virtualization cannot reliably run
  the amd64 eScriptorium containers.

## 中文

### 可靠性与显示

- Docker 安装程序下载也加入 .NET、Python/OpenSSL 和 curl 三层回退。
- 自动检查、安装和更新 WSL 2；如果 Windows 需要重启，会注册一次性自动续装任务，
  登录后继续安装。
- 自动启动 Docker Desktop 服务并切换到 Linux 容器。
- Compose 启动失败会自动保留数据卷并重试，诊断信息写入 `studio.log`。
- 自动检测并安装 Microsoft Edge WebView2 Runtime；内嵌镜像使用 GPU 兼容模式，
  减少部分笔记本或远程桌面中的空白页面。
- 扩展 Unicode 字体回退，并按 DPI 自动调整表格表头和行高，改善中文、英文、
  荷兰语、变音符号及长 s 的显示。
- Word 文档改用兼容性更好的 Arial / Microsoft YaHei 字体。

### Windows 不可避免的前提

- 机器级 WSL/Docker 安装需要确认一次 Windows UAC。
- Docker 服务条款需要用户确认一次。
- 启用 WSL 2 后 Windows 可能需要重启一次。
- ARM Windows 或未启用硬件虚拟化的设备无法可靠运行 amd64 eScriptorium 容器。
