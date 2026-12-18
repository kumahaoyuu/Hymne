# Hymne v1.0.1

Windows 上的 AI 桌面伙伴。电脑运行训练或仿真任务时，Hymne 可以通过微信提醒你查看进度、处理报错或回复程序的输入请求。

**[▶ 观看宣传片](https://kumahaoyuu.github.io/Hymne/)**　·　03:15　·　中英字幕　·　[下载 Windows 版](https://github.com/kumahaoyuu/Hymne/releases/download/v1.0.1/HymneSetup.exe)

[![Hymne 宣传片《电脑在跑，你也可以。》点击封面在线观看，时长 3 分 15 秒](docs/hymne-film.jpg)](https://kumahaoyuu.github.io/Hymne/)

## [下载 HymneSetup.exe](https://github.com/kumahaoyuu/Hymne/releases/download/v1.0.1/HymneSetup.exe)

**Windows 10 / 11 x64**　·　在线安装器约 612 KiB　·　需要 .NET Framework 4.8　·　[版本说明](https://github.com/kumahaoyuu/Hymne/releases/tag/v1.0.1)

### v1.0.1 更新

- **微信回复弹窗**　直接托管 Python 脚本时，可回复 Tk 的「保存 / 不保存 / 取消」和 Windows 上 `messagebox.askyesno` 的「是 / 否」。
- **无提示输入**　默认识别 `input()` 和 `sys.stdin.readline()`，无需额外开启。
- **异常摘要**　显示 ValueError、KeyError、IndexError、PermissionError 或 RuntimeError，并给出排查建议。
- **进度提醒**　支持脚本仅向工作目录的 `train.log` 写入进度。上一阶段达到 100% 后，下一阶段会重新计数，提醒合并规则保持不变。

### 安装步骤

遇到“很少有人下载”的提示？[查看 Edge 下载图解](#edge-download)。

1. 打开安装器，选择安装位置。点击文件夹图标选择目录，安装器会在其中创建 Hymne 文件夹。
2. 按需勾选「创建桌面快捷方式」和「开机自启动」。首次安装默认创建桌面快捷方式，开机自启动默认关闭。
3. 点击「下载并安装」。安装器会自动下载约 511 MiB 的资源，校验后安装。建议预留 1.5 GB 可用空间。下载中断时，重新选择同一个安装位置即可继续。
4. 点击「打开 Hymne」。首次使用需设置聊天模型和看屏模型，随后可以在工作台左侧扫码连接微信。

安装器支持中文和 English。登录 Windows 后自动启动时，工作台会收至系统托盘。可在 Windows 设置的「应用 → 启动」中关闭自启动。

<a id="edge-download"></a>

## Edge 提示“很少有人下载”时怎么办？

Hymne 安装器目前未签名，Edge 可能会显示“发布者未知”。请先确认安装器来自 [Hymne v1.0.1 发布页](https://github.com/kumahaoyuu/Hymne/releases/tag/v1.0.1)。以下步骤仅适用于截图中的“很少有人下载”提示。如果提示检测到病毒或恶意软件，请停止安装。

**1. 打开下载菜单，选择「保留」。**

在 Edge 下载列表中找到 `HymneSetup.exe`，点击文件右侧红圈里的 **「…」**，然后选择 **「保留」**。

<img src="docs/edge-1.png" width="516" alt="Edge 下载列表中，点击 HymneSetup.exe 右侧的三个点">

**2. 展开「删除」右侧的选项。**

在“打开前请确保信任”窗口中，点击 **「删除」右侧的向下箭头**，不要点击「删除」本身。

**3. 选择「仍然保留」。**

点击展开菜单中的 **「仍然保留」**。保存完成后，核对文件与[同一版本的 SHA-256 校验值](https://github.com/kumahaoyuu/Hymne/releases/download/v1.0.1/SHA256SUMS.txt)一致，再点击「打开文件」启动安装器。

<p>
  <img src="docs/edge-2.png" width="45%" alt="第 2 步，点击删除按钮右侧红圈中的下拉箭头">
  <img src="docs/edge-3.png" width="45%" alt="第 3 步，在展开的菜单里选择仍然保留">
</p>

<details>
<summary>如何核对安装器的 SHA-256？</summary>

在下载文件夹里打开 PowerShell，运行下面的命令。若文件名中带有 `(1)`，请按实际文件名修改命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\HymneSetup.exe'
```

将输出中的 `Hash` 与 `SHA256SUMS.txt` 中 `HymneSetup.exe` 对应的值逐位比较，忽略字母大小写。如果不一致，请不要运行。

</details>

## 三条可以直接发给微信助手的指令

- 「帮我托管桌面上的 train.py，每完成 10% 通知我一次」需要本机装好 Python 和脚本依赖，程序输出中应包含进度。
- 「托管列表」可查看本次会话中已开启微信提醒的任务。
- 转发一份代码文件，收到「收到啦~接下来要做些什么吗」后，发送「用 VS Code 打开它，不要运行」。需要运行时请先核对代码来源，再按提示确认。

## 如何回复托管任务

收到等待通知后，按 `托管 任务编号 提示码 内容` 的格式回复，例如 `托管 A1B2C3 D4E5F6 保存`。请换成这次通知里的两个编号。空行回复「回车」。选项提交后，等待程序回传最终结果。

弹窗回复适用于直接托管、在脚本开头导入 tkinter 的 Python 脚本。按钮组需唯一匹配且可用。其他弹窗请回电脑处理。仅观察已有进程时无法接管输入。

## 升级与卸载

升级前请等待当前任务结束，从托盘退出旧版，再用新版安装器安装到原目录。

打开 **设置 → 通用 → 应用管理 → 卸载 Hymne** 即可选择卸载方式。也可以从托盘退出后，在 Windows 设置的「应用」里卸载。

- **仅卸载应用** 为默认选项。移除本次安装的程序、快捷方式和启动项，保留本机设置与历史记录。
- **彻底卸载** 需勾选「同时永久删除本机数据」并确认。额外清除本机保存的 API 密钥、微信绑定、聊天与任务记录、用量数据、应用截图缓存和导入的素材副本。此操作不可撤销，其他沿用同一份本机配置的旧版也会受影响。

两种方式都会保留个人工作文件、备份、已下载的微信附件和原始素材。卸载不会撤销服务商签发的密钥，或删除微信和其他服务中的数据。

当前安装器未进行代码签名。[查看版本说明和 SHA-256 校验文件](https://github.com/kumahaoyuu/Hymne/releases/tag/v1.0.1)
