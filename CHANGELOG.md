# 更新日志

本项目的所有重要变更都记录在此文件中。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。
发布产物由 GitHub Actions 在推送 `v*` tag 时自动构建并附加 APK。

## [2.4.6] - 2026-12-10

### 新增
- Tailscale / EasyTier 组网支持保存多个配置：主界面菜单打开配置管理列表，可新建、点击编辑、长按删除（二次确认）；连接编辑页的下拉框可选择任意一条配置绑定
- Tailscale 运行节点记录所属配置，连接到不同配置时会先停止旧节点再按新配置重启，避免复用错误账号的 tsnet 节点

### 改进
- 美化悬浮工具栏「粘贴文本」对话框：输入框改为圆角填充 + 描边样式，去掉默认下划线并增大内边距；配色随深色/浅色主题自动适配；历史记录标题弱化、「清空」使用强调色并带涟漪反馈，历史条目改为自绘行样式与细分隔线；对话框最大宽度限制 420dp

### 构建
- 重编 freeRDPCore AAR；补丁 12 支持将旧样式源码树升级为新样式
- README、技术设计与 Tailscale 集成设计文档同步多配置与界面说明

## [2.4.5] - 2026-11-29

### 修复
- 修复 Android 上 EasyTier 实例仍无法启动（`Operation not permitted`）：设置 `bind_device = false` 只影响隧道监听，SOCKS5 监听若绑定 `127.0.0.1` 仍会按地址反查网卡并调用 `SO_BINDTODEVICE("lo")`，非 root 应用缺少 `CAP_NET_RAW` 导致 `EPERM`。现将 `socks5_proxy` 改为 `socks5://0.0.0.0:<port>`（未指定地址时不绑网卡），RDP 侧仍通过 `127.0.0.1` 回环访问

### 安全
- EasyTier 内置 SOCKS5 无认证，绑定 `0.0.0.0` 后同一局域网/虚拟网段内的设备可访问该代理端口，请仅在可信网络使用

## [2.4.4] - 2026-11-29

### 修复
- 修复 Android 上 EasyTier 组网实例无法启动：`flags.bind_device` 默认开启，非 root 应用没有 `CAP_NET_RAW`，`SO_BINDTODEVICE` 返回 `EPERM`（Operation not permitted），实例启动失败并等待 60s 后提示"EasyTier 启动超时"。现在 `[flags]` 显式设置 `bind_device = false`，EasyTier 连接可正常建立

## [2.4.3] - 2026-11-25

### 新增
- 悬浮工具栏"粘贴文本"增加历史记录：每次确认粘贴自动保存文本，最多保留 30 条、最新在前、重复内容自动去重置顶；点击历史条目回填输入框（可再编辑后粘贴），长按删除单条，支持一键清空，避免同样的消息反复输入
- 历史存于应用私有 SharedPreferences（JSON），仅保存在本机，不上传远端

### 构建
- 重编 freeRDPCore AAR；补丁 12 支持将无历史的旧源码树升级为带历史版本
- README / SOURCE / 技术设计文档同步粘贴历史说明

## [2.4.2] - 2026-11-24

### 修复
- 修复悬浮工具栏"粘贴文本"失效：输入框关闭后的焦点回调会重新上传旧系统剪贴板，覆盖待粘贴内容；现粘贴前同步本地剪贴板，避免旧值回写
- 将远端剪贴板写入到 Ctrl+V 的等待从 50ms 调整为 200ms，降低跨通道时序竞争导致的粘贴失败

### 构建
- 重编 freeRDPCore AAR，粘贴补丁支持升级已有 2.4.x 源码树
- 修复本地 release 构建复制到临时目录后找不到 `peerrdp-secrets`、导致回退 debug 签名的问题；通过 `PEERDP_SECRETS_DIR` 传递私有密钥目录绝对路径，已验证 APK 与私有 release JKS 证书一致

## [2.4.0] - 2026-11-20

### 新增
- 悬浮工具栏新增"粘贴文本"按钮：点击弹出本地输入框，用户可在手机端输入/粘贴任意文本（含中文），点击"粘贴"后通过剪贴板 + Ctrl+V 发送到远端，避开客户端 IME 直接输入 RDP 的兼容性问题

### 构建
- 新增 `ic_content_paste` 矢量图标、`menu_paste` 字符串资源
- `FloatingToolbar.Listener` 新增 `onPasteText()` 回调
- `SessionActivity` 新增 `showPasteTextDialog()` / `pasteTextToRemote()`

## [2.3.8] - 2026-11-19

### 变更
- 回退客户端输入法文本输入，改用受控端输入法：`onCreateInputConnection` 恢复上游 `TYPE_NULL` + `BaseInputConnection`，本地输入法不再拦截文本，按键直接发往远端，由远程机器的输入法处理中文输入

### 构建
- 重编 freeRDPCore AAR（补丁 11/11：SessionView InputConnection 回退）

## [2.3.7] - 2026-11-19

### 修复
- 回退剪贴板粘贴为 Java 方式（`sendClipboardData` + Ctrl+V via `processVirtualKey`），native `pasteTextViaClipboard` 在 VRDP 上无法完成粘贴（仅出数字）；保留 PasteThread 后台执行避免阻塞 UI，并加 50ms（剪贴板→Ctrl+V）+ 200ms（Ctrl+V→下一次）延迟缓解次序问题

### 构建
- 重编 freeRDPCore AAR（补丁 11/11：SessionInputManager 粘贴改回 Java 方式）

## [2.3.6] - 2026-11-19

### 修复
- 修复 VirtualBox VRDP 上中文输入只出数字的问题：`pasteTextViaClipboard` 阻塞 UI/IME 线程（最多 2 秒）导致输入法行为异常、粘贴失败；改由独立 `HandlerThread` 后台线程执行粘贴，UI 线程立即返回

### 构建
- 重编 freeRDPCore AAR（补丁 11/11：SessionInputManager 新增 PasteThread 后台线程）

## [2.3.5] - 2026-11-19

### 修复
- 修复 VirtualBox VRDP 等服务器上剪贴板粘贴失败：cliprdr 通道的 FormatList 与输入通道的 Ctrl+V 跨通道乱序，服务器可能先处理 Ctrl+V 再收到 FormatList，导致远端粘贴时无剪贴板数据；现 `pasteTextViaClipboard` 先等待服务器 `FormatListResponse` 确认再发送 Ctrl+V

### 构建
- 重编 freeRDPCore AAR（native 新增 `pasteFormatListAckEvent` 跨通道同步）

## [2.3.4] - 2026-11-19

### 修复
- 修复受控机无法输入：ASCII 可打印字符恢复走扫描码（所有服务器均支持），不再全部强制剪贴板粘贴；仅非 ASCII 文本（中文等）在服务器不支持 Unicode 键盘事件时走剪贴板粘贴
- 修复 VirtualBox VRDP 等服务器上连续输入中文次序错乱：RDP 剪贴板为懒投递，服务器在远端应用粘贴时才回拉数据，连续写入会互相覆盖；改为 native 层投递确认同步——`pasteTextViaClipboard` 写剪贴板 + Ctrl+V 后阻塞等待 `server_format_data_request` 确认服务器已收到数据，确认后才返回，杜绝后一次覆盖前一次

### 构建
- 修复 `build-freerdpcore-aar.sh` 增量构建失败：rsync 未排除 `freeRDPCore/src/main/cpp/external`，openssl 源码被 `--delete` 清掉而 `.cxx` stamp 仍在，cmake 跳过解压直接 configure 失败；已加排除项
- 重编 freeRDPCore AAR（native 新增 `pasteDeliveredEvent` 同步机制，补丁 11/11 更新 `SessionInputManager` commitText 逻辑）

## [2.3.3] - 2026-11-19

### 修复
- 所有可打印文本（ASCII 与非 ASCII）统一走「写剪贴板 + Ctrl+V」上屏，不再区分 ASCII/非 ASCII：避免受控端开启中文输入法时，ASCII 扫描码被远端 IME 拦截组词导致输入异常；仅回车、制表符等控制字符仍走虚拟键

### 构建
- 重编 freeRDPCore AAR（补丁 11/11 更新：`SessionInputManager` 简化 commitText 逻辑）

## [2.3.2] - 2026-11-19

### 修复
- 修复 VirtualBox VRDP 等服务器上中文仍无法输入的问题：不再依赖 `isUnicodeInputSupported` 判断（部分服务器即使声明 `INPUT_FLAG_UNICODE` 也不真正处理 Unicode 键盘事件），非 ASCII 文本统一走「写剪贴板 + Ctrl+V」上屏
- 剪贴板粘贴增加 50ms 延时与队列：确保服务器已处理剪贴板格式列表后再触发粘贴，连续上屏时避免后一次剪贴板内容覆盖前一次

### 构建
- 重编 freeRDPCore AAR（补丁 11/11 更新）

## [2.3.1] - 2026-11-19

### 修复
- 修复在不支持 Unicode 键盘事件的 RDP 服务器（如 VirtualBox VRDP）上无法输入中文等非 ASCII 文本的问题：服务器能力协商会关闭客户端的 Unicode 输入，原扫描码回退无法表示 CJK 字符导致被丢弃；现检测到服务器不支持 Unicode 键盘输入且提交文本含非 ASCII 字符时，回退为「写入共享剪贴板 + Ctrl+V」上屏（剪贴板通道在这些服务器上始终可用）

### 构建
- 重编 freeRDPCore AAR（补丁 11/11 更新：`SessionInputManager` 新增剪贴板粘贴回退）

## [2.3.0] - 2026-11-19

### 新增
- 新增「问题反馈」入口（主界面菜单 → 问题反馈）：填写问题/需求描述与联系方式，可附带设备信息、logcat 与应用日志文件，经系统分享或邮件发送

### 修复
- 修复客户端输入法文本无法上屏：FreeRDP 默认关闭 Unicode 输入，连接现显式传入 `/kbd:unicode:on`，中文等非 ASCII 提交才能发送到远端
- 修复远端输入法失效：输入法提交的可打印 ASCII 恢复为扫描码发送，远端输入法组词与浮层键盘锁定的 Ctrl/Win 组合键（如 Ctrl+Space）继续生效
- 输入法提交的回车/制表符改为发送真实按键；`SessionView` 声明 `onCheckIsTextEditor`，输入法附着更稳定

### 构建
- 重编 freeRDPCore AAR（补丁 11/11 更新）

## [2.2.0] - 2026-11-19

### 新增
- 移动端文本输入不再依赖服务器输入法：客户端输入法在本地组词，提交后的文本以 RDP Unicode 按键事件发送到远端
  - 退格/向后删除发送 `VK_BACK` / 扩展 `VK_DELETE`，输入法回车发送 `VK_RETURN`
  - 组词与候选框保留在客户端，仅上屏文本进入远端
- 连接编辑新增更大分辨率：2560×1600、2880×1800、3440×1440、3840×2160

### 构建
- `scripts/build-freerdpcore-aar.sh` 新增补丁 11/11（`SessionView` / `SessionInputManager` 客户端文本输入），并重编 freeRDPCore AAR

## [2.1.2] - 2026-11-19

### 安全
- 升级 FreeRDP 3.33.0 → 3.33.1，修复 11 个安全公告（含客户端侧 use-after-free、越界读等）
- 升级 uriparser 1.0.2 → 1.0.3，修复 CVE-2026-48841（`ComposeQueryEngine` 整数溢出），并重编 freeRDPCore AAR
- 关闭 `allowBackup`，避免包含 RDP 密码、Tailscale pre-auth key、EasyTier 网络密钥的数据库随系统备份外泄
- 引擎 AAR 合并的 6 个导出组件（含带 `freerdp://` BROWSABLE intent-filter 的 SessionActivity）改为不导出

### 修复
- 修正 EasyTier 原生库版本：此前 `.so` 实际为 v2.6.4，现按 v2.7.1 源码重编（版本串 `EasyTier-v2.7.1`）
  - v2.7.1 的 JNI 库改为静态链接 `easytier-ffi`，两个 `.so` 与 APK 体积相应增大

### 构建
- `scripts/build-freerdpcore-aar.sh` 默认 FreeRDP 改为 3.33.1、uriparser 改为 1.0.3
- README/BUILD/SOURCE/THIRD_PARTY_NOTICES/设计文档同步引擎版本与重编日期

## [2.1.1] - 2026-11-19

### 变更
- 升级 EasyTier 至 v2.7.1（JNI 常量、`scripts/build-easytier-so.sh`、README/SOURCE/THIRD_PARTY_NOTICES 同步）

### 修复
- 移除主界面 Tailscale 配置悬浮按钮（配置入口统一收敛到连接编辑页）

### 构建
- `scripts/*.sh` 补齐可执行位（原先以 100644 提交，直接 `./scripts/xxx.sh` 会报权限不足）
- `tsnet-android/` 归档 gobind 生成的 Java 源码 jar

## [2.1.0] - 2026-11-18

### 新增
- 集成 EasyTier 组网：`no_tun=true` + 应用内 SOCKS5 模式，不申请 VpnService 权限，可与 Tailscale 方案共存
- `docs/easytier-integration-design.md` 集成设计文档

## [2.0.1] - 2026-11-09

### 修复
- freeRDPCore 剪贴板 Provider authority 改为 `com.peerrdp.freerdpcore.clipboard`，
  修复与其它内嵌 freeRDPCore 的应用共存安装时报 `INSTALL_FAILED_CONFLICTING_PROVIDER(-13)`

## [2.0.0] - 2026-11-08

### 变更
- 项目由 AnRDP 更名为 PeerRDP：`applicationId` 由 `com.anrdp` 改为 `com.peerrdp`，
  与 v1.0.1 属不同应用，**无法覆盖升级，需先卸载旧版**

### 新增
- 集成 Tailscale（tsnet）：RDP 连接可经 tailnet 虚拟网络建立
- `docs/n2n-integration-design.md` 集成设计文档

### 构建
- tsnet wrapper（Go module）源码入库，新增 `scripts/build-tsnet-aar.sh`
- tsnet AAR 体积优化：`-s -w`、`-trimpath`、`ts_omit_*` 特性裁剪
- release 签名支持回退读取 `../peerrdp-secrets/keystore.properties`
- 修复状态栏图标在白色背景下不可见

## [1.0.1] - 2026-11-08

### 变更
- 首个使用固定 release 签名密钥的发布（可长期覆盖升级）

## [1.0.0]

首个版本（标记为已撤销：当时 CI 未注入签名密钥，产物为临时 debug 签名，无法覆盖升级，Release 与 tag 已删除）。
