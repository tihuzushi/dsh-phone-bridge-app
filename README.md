[English](README.en.md) | 中文

# DSH Phone Bridge — Android 客户端

在手机上打开并操作电脑上运行的 **DeepSeek Harness**。手机负责显示与输入；模型调用、文件读写与终端命令在电脑上执行。

- **连接**：App 内置 `tsnet` 用户态 Tailscale 节点，登录一次 Tailscale 账号后长期保存；电脑端由 DSH 插件运行同样的节点。App 不创建系统 VPN 连接。
- **远程使用**：手机用 4G/5G、电脑放在家里，两端登录同一个 Tailscale 账号即可连接，不要求同一 Wi-Fi。tailnet 内优先点对点直连；直连不可用时由 Tailscale 的 DERP 中继转发加密流量。
- **数据位置**：会话、工作区、插件与密钥保存在电脑上，手机端不保存副本。
- **离线界面**：未连接时显示与 DSH 在线界面结构一致的离线界面，连接参数在其中的设置面板里修改。
- **局域网直连**：同一 Wi-Fi 下可以改走直连，填写电脑 IP 与端口即可。

> 电脑端在另一个仓库：**[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)**。先装好电脑端插件，手机才有可连接的入口。

## 📦 下载 APK

- **短链（始终指向最新版本）**：<https://www.hanhaichem.cn/dsh.apk>
- 当前版本（2.4.6）直链：<https://www.hanhaichem.cn/wp-content/uploads/2026/11/DSH-Phone-Bridge-2.4.6.apk>
- GitHub Releases：<https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest>

下载后核对哈希：

```powershell
Get-FileHash .\DSH-Phone-Bridge-2.4.6.apk -Algorithm SHA256
# 应为 A4DFCFE7588524B2D9C76CBDCDBD2DB2A8CB16E0CCD693091CD0E18D9A5E3D6C
```

短链在每次发版后指向新文件，README 里的版本直链随之更新。

🎬 作者 B 站主页

<https://space.bilibili.com/157183587>

---

## 部署步骤

整个项目分两部分：电脑上的 DSH 插件（桥接服务与手机版界面）和手机上的本 App。两端通过 Tailscale tailnet 连接。

### 第 0 步：准备

| 需要 | 说明 |
|---|---|
| 一台 Windows 电脑 | 已安装 DeepSeek Harness（DSH），界面可以正常打开 |
| 一台安卓手机 | Android 8.0（API 26）及以上 |
| 一个 Tailscale 账号 | 免费版即可，注册地址：<https://login.tailscale.com/start> |

### 第 1 步：配置电脑端

1. 在 DSH 中打开 **设置 → 插件 → 添加插件**，填入：

   ```
   https://github.com/tihuzushi/dsh-phone-bridge
   ```

   安装完成后**重启 DSH**。
2. 打开 **设置 → DSH Phone Assistant**，确认状态为 **运行中**。
3. 首次使用时，在 **内置 Tailscale** 卡片里点 **打开登录链接**，在浏览器中登录你的 Tailscale 账号；卡片状态变为 **已连接** 后，会显示设备名与 tailnet 地址。
4. 记下 **配对** 卡片中的 6 位配对码。

电脑端插件自带 tailnet 节点，电脑无需另行安装 Tailscale。登录状态保存在电脑上，重启后继续有效。

### 第 2 步：在手机上安装本 App

1. 用上方链接下载 `DSH-Phone-Bridge-2.4.6.apk`。
2. 在手机上打开安装包，允许 **安装未知来源应用**。APK 使用项目固定的签名密钥，未上架应用商店。

### 第 3 步：在手机端登录 Tailscale

1. 打开 App。未连接时显示离线界面，状态行显示 **正在连接电脑…** 或 **请配置电脑地址和配对码**。
2. 点离线首页的 **连接设置** 按钮打开设置面板，再选 **连接设置** 标签页。
3. 点 **登录 Tailscale**，在浏览器中登录与电脑端**同一个** Tailscale 账号，然后回到 App。
4. 等 **Tailscale 状态** 变为 **已连接**。

### 第 4 步：选择电脑并配对

1. 在 **连接设备** 列表中选择你的电脑，列表来自 tailnet。
2. 填写第 1 步记下的 6 位配对码。
3. 点 **保存并连接**。

App 随后打开电脑上的 DSH 页面，手机版布局由电脑端插件注入。下次启动 App 会用保存的地址与配对码自动连接。

### 备用：同一局域网直连

1. 在 **连接设置** 面板里把连接方式切到 **局域网直连**。
2. 勾选 **手动输入 IP（可选）**，填入 `电脑IP:8765`。
3. 填写配对码，点 **保存并连接**。

此方式在电脑端需要允许 8765 端口入站（Windows 防火墙选择专用网络）。

### 常见问题

| 现象 | 处理 |
|---|---|
| 一直显示 **正在重连 / 重新连接中** | App 会按 1.5–8 秒的间隔自动重试，界面保持可操作。检查电脑端内置节点是否为 **已连接**，以及配对码是否与电脑端一致 |
| 输错配对码 | App 继续自动重试，并在离线界面的状态行提示 **配对码不正确，正在重试…**。到电脑设置页核对当前码，或直接填入正确码后点 **保存并连接** |
| 设备列表为空 | 手机端尚未登录 Tailscale，或电脑端内置节点未连接 |
| 电脑端显示 **未运行** | 插件没有启动：重启 DSH；检查 8765 端口是否被占用 |
| 换了电脑或重装了插件 | 电脑端配对码会重新生成，按新码重新配对 |
| 想改连接参数 | 未连接时点离线首页的 **连接设置** 按钮，再选 **连接设置** 标签页；在线时在 DSH 设置面板里选 **连接设置** 标签页 |

---

## 界面

### 离线界面

未连接时 App 显示离线界面，结构与配色和 DSH 在线界面一致：顶栏、欢迎区、输入框占位、设置面板。设置面板包含 **账号与余额**、**通用设置**、**模型**、**内置插件**、**Agent 预设**、**连接设置** 标签页。

- **通用设置**：语言（中文 / English）、外观（浅色 / 深色 / 跟随系统）、字号大小、下载的文件、App 版本与 **检查更新**。权限、工作步骤、性能与用量等与电脑端相关的行显示为占位值，连接后在电脑端 DSH 的设置面板里调整。
- **连接设置**：Tailscale 账号（状态、登录 / 退出登录）、连接设备（内置 Tailscale / 局域网直连、设备列表、手动输入 IP、配对码、保存并连接）、当前连接（刷新页面、重新配对）。

### 在线界面

连接成功后显示电脑上的 DSH 页面。手机版布局由电脑端插件注入：抽屉导航、顶栏菜单、面板标题内联按钮、文件预览与下载、外观与字号设置入口。

## 连接与重试

- 启动时用保存的地址与配对码立即发起连接，不等待离线界面加载完成。
- 连接失败后按 1.5 秒起、逐次加倍、上限 8 秒的间隔重试；电脑端返回 `Retry-After` 时按该值等待（上限 16 秒）。
- 重试期间停留在当前界面，只在离线界面的状态行显示进度，设置面板保持可操作。
- 配对码错误时 App 继续重试；电脑端换了配对码后，填入新码即可连接。
- Tailscale 登录状态保存在 App 私有目录，重启 App 时自动恢复，不需要重复登录。

## 运行流程

1. 用内置 `tsnet` 节点登录 tailnet，读取账号中的设备列表。
2. 为选中的电脑建立本机回环 HTTP 代理，经 tailnet 访问电脑的 8765 端口。
3. 用配对码换取 `dsh_phone` cookie，在 WebView 中打开 DSH。
4. 文件预览、下载与「用其他应用打开」使用 App 自己的下载目录与 FileProvider。

## 版本与更新

设置面板 **通用设置 → App 版本** 显示当前版本，旁边是 **检查更新**：

- 请求 GitHub Releases API 的最新 release（`api.github.com/repos/tihuzushi/dsh-phone-bridge-app/releases/latest`），与当前版本比较。
- 有新版本时弹窗显示版本号与该 release 的更新日志。按钮为 **直接下载**（用系统浏览器打开下载地址）、**复制下载链接**、**稍后**。
- 下载地址优先取 release 说明中的镜像链接，其次是短链 `https://www.hanhaichem.cn/dsh.apk`。APK 由浏览器下载，App 内不执行安装。

当前版本：**2.4.6**（versionCode 74）。

## 自己编译

需要 JDK 17、Android SDK（`platforms/android-34` 与 `build-tools/34.0.0`），以及 `android/libs/tsnetmobile.aar`（不在本仓库内，见下节）。

```powershell
# 1) 生成 tsnet 绑定（只需一次）
#    gomobile bind -target=android/arm64,android/amd64 -androidapi 26 `
#        -o android/libs/tsnetmobile.aar ./tsnetmobile
#    构建脚本会从 aar 中解出 classes.jar 与 jni/*.so

# 2) 编译。没有签名密钥时产出未签名 APK
$env:HP_STORE_PASS = "<你的 keystore 密码>"
powershell -ExecutionPolicy Bypass -File android\build-apk.ps1 `
    -Version 2.4.6 -VersionCode 74 `
    -KeystorePath C:\path\to\your.jks
```

产物：`android/dist/DSH-Phone-Bridge-<version>.apk`。构建流程为 aapt2 → javac → d8 → zipalign → apksigner，不依赖 Gradle。

### 仓库里没有的文件

| 路径 | 说明 |
|---|---|
| `android/libs/tsnetmobile.aar`（约 30 MB） | `gomobile` 打包的 Tailscale `tsnet`（BSD-3-Clause），属于构建产物，本地生成 |
| `android/keystore/*.jks` | 签名密钥，不进入仓库 |
| `android/dist/*.apk` | 构建产物；正式包只放在 Releases |

`tsnet` 属于 Tailscale Inc.，本项目按其 BSD-3-Clause 许可证调用其公开 API。APK 内的 `libgojni.so` 还静态链接了 Tailscale 的依赖模块，完整版权声明与许可证全文见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)，同时打包进 APK：`assets/licenses/THIRD-PARTY-NOTICES.txt`。

## 结构

```
android/
  build-apk.ps1                       # aapt2 + javac + d8 + zipalign + apksigner
  app/src/main/
    AndroidManifest.xml
    java/com/harness/phone/v2/
      MainActivity.java               # WebView、连接与重试、文件桥
      ConnectionSettingsActivity.java # Tailscale 登录 / 选设备 / 配对码 / 检查更新
      UpdateChecker.java              # 检查更新与更新日志弹窗
      TsnetManager.java, TsnetService.java
      FileOpenService.java, HarnessFileProvider.java
    res/                              # 图标、主题、字符串
    assets/offline/                   # 离线界面：未连接时显示的页面
```

## 许可证

本仓库自己的代码（Java、离线界面的 JavaScript/CSS、构建脚本）以 **MITNC-1.0**（MIT + No Claude）发布，见 [LICENSE](LICENSE)。MITNC-1.0 在 MIT 条款的基础上排除 Anthropic, PBC 及其关联方，属于 source-available 许可证，未获 OSI 认可；以 [LICENSE](LICENSE) 中的全文为准，上游文本见 <https://github.com/the-shop/mitnc>。

本次改许可之前的提交与已发布版本仍适用 MIT 许可证。

APK 内含的 `libgojni.so`（内置 Tailscale 用户态节点）静态链接了 29 个第三方 Go 模块：BSD-3-Clause × 16、BSD-2-Clause × 2、MIT × 5、Apache-2.0 × 6。这些第三方组件仍适用各自的许可证；它们均属宽松许可证，与本项目的 MITNC-1.0 兼容，二进制再分发时要求保留版权声明与许可证全文，完整清单在 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

该清单由 `go version -m libgojni.so` 从 APK 中的库读取生成。

## 相关仓库

- **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)** — 电脑端 DSH 插件：桥接服务、手机版界面、配对码与端口设置、内置 tailnet 节点
- **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** — 本仓库：安卓客户端

---

## 作者

B 站主页

<https://space.bilibili.com/157183587>
