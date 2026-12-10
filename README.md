# PeerRDP

PeerRDP 是一个面向 Android 的远程桌面（RDP）客户端。引擎基于 [FreeRDP](https://github.com/FreeRDP/FreeRDP) 3.33.1，以预编译 AAR 形式集成；应用层使用 Kotlin + Room。可选集成 Tailscale（tsnet）或 [EasyTier](https://github.com/EasyTier/EasyTier) 组网：通过应用内本地 SOCKS5 代理连接目标主机。

> 本项目为独立开发，与 FreeRDP、Tailscale、EasyTier 项目无隶属或背书关系。

## 功能

- RDP 连接配置的增删改查（名称、主机、端口、用户名、密码、分辨率）
- 分辨率：自适应 / 1280×720 / 1600×900 / 1920×1080 / 2560×1440 / 2560×1600 / 2880×1800 / 3440×1440 / 3840×2160 / 1024×768
- 触摸指针、手势操作与可展开的浮动工具条
- 英文/符号键直接发送扫描码；中文建议使用远端输入法上屏
- 悬浮工具栏提供「粘贴文本」：在手机本地输入框中输入或粘贴任意文本，确认后同步本地与远端剪贴板并发送 Ctrl+V，由远端应用完成粘贴；自动保存最近 30 条历史记录，点击历史回填、长按删除单条、可一键清空
- 连接配置复制后新建
- Tailscale（可选）：可保存多个 Headscale 配置（控制面 URL / pre-auth key / 节点名），每个 RDP 连接绑定其中一条；RDP 流量经应用内 tsnet 的本地 SOCKS5 代理进入 tailnet（用户态运行，不申请 `VpnService`，不与系统其他 VPN 冲突）
- EasyTier（可选）：可保存多个网络配置（网络名 / 网络密钥 / 对等节点），每个 RDP 连接绑定其中一条；以 no_tun 模式运行并将流量交给内置 SOCKS5，同样不申请 `VpnService`。与 Tailscale 配置互斥

## Tailscale 组网（可选）

1. 准备自托管 Headscale 控制面（部署与 nginx 反代说明见 `peerrdp-secrets/network-setup-guide.md`）。
2. 目标 Windows 主机安装 Tailscale 客户端并加入同一 tailnet，记录其 `100.x.y.z` 虚拟 IP。
3. 打开主界面右上角菜单 →「Tailscale 配置」，在配置列表中点击「新建」，填写控制面 URL、pre-auth key、节点名后保存（可保存多个配置，长按条目可删除）。
4. 编辑 RDP 连接，在「组网方式」下拉框选择 Tailscale，再选择该配置；主机地址填写目标主机的 tailnet IP（当前未使用 MagicDNS）。
5. 点击连接：应用自动启动 tsnet 并等待节点进入 `running`（最长 60 秒），随后通过 `127.0.0.1` 上的 SOCKS5 代理发起 RDP。直连或 DERP 中继由 Tailscale 自动选择。

当前限制：没有前台服务与状态页，应用进程被系统回收后 tsnet 随之停止；界面只提供单套 tsnet 配置的快捷编辑，暂不支持配置列表与删除。

## EasyTier 组网（可选）

1. 准备一个 EasyTier 公共节点或按官方文档自建 public server（例如 `tcp://your-vps:11010`），作为双方的对等节点。
2. 目标 Windows 主机安装 [EasyTier](https://github.com/EasyTier/EasyTier/releases)（GUI 或命令行均可），用相同的网络名与网络密钥加入网络，保持在线。
3. 在 Windows 端查看本机虚拟 IP：EasyTier GUI 的节点列表，或 CLI 执行 `easytier-cli node`，记下 `virtual_ipv4`（默认 `10.144.144.x` 网段）。
4. 打开主界面右上角菜单 →「EasyTier 配置」，点击「新建」填写名称、网络名、网络密钥、对等节点（每行一条），虚拟 IP 默认 DHCP 自动分配；保存（可保存多个配置，长按条目可删除）。
5. 编辑 RDP 连接，在「组网方式」下拉框选择该 EasyTier 配置；主机地址填写目标主机的 EasyTier 虚拟 IP。
6. 点击连接：应用启动 EasyTier 实例并等待就绪（最长 60 秒），随后通过 `127.0.0.1` 上的 SOCKS5 代理发起 RDP。

当前限制：与 Tailscale 一样没有前台服务，进程被回收后实例停止；v1 仅 no_tun + SOCKS5，不会接管系统全局流量，因此只能访问 EasyTier 虚拟网络内的地址。

## 环境要求

| 项 | 版本 |
| --- | --- |
| JDK | 17+ |
| Android SDK | platform 37 / build-tools 37.0.0 |
| Gradle | 由 wrapper 提供（9.6.1） |
| AGP | 9.2.1（AGP 9 已内置 Kotlin 支持） |
| Go / gomobile | 仅重编 tsnet AAR 时需要：Go 1.27.1 + `golang.org/x/mobile` |
| Rust / cargo-ndk | 仅重编 EasyTier 原生库时需要：Rust stable + `aarch64-linux-android`、cargo-ndk、NDK r28+、protoc |

## 构建

```bash
export ANDROID_HOME=/path/to/android-sdk   # 或使用仓库上一级 tools/android-sdk
bash scripts/build-app.sh                  # debug  → app-debug.apk
bash scripts/build-app.sh release          # release → app-release.apk（固定 release 密钥签名）
```

产物会复制到仓库根目录。构建脚本会校验 APK 内容、权限清单、EasyTier 原生库的 16KB 页对齐及 zipalign。

release 签名优先读取仓库根目录的 `keystore.properties`（CI 使用）；否则读取 `PEERDP_SECRETS_DIR/keystore.properties`，未设置该环境变量时尝试相邻的 `../peerrdp-secrets/keystore.properties`。本地 `build-app.sh` 会将该变量默认设为相邻私有目录的绝对路径，使临时构建目录也能读取同一把私有 release 密钥，也可自行设置变量覆盖路径。所有配置均缺失时回退 debug 签名，此类 APK 不能覆盖安装正式版。

更详细的构建说明、环境布局与「勿回退」约束见 [BUILD.md](BUILD.md)。

仓库已附带两个预编译 AAR：引擎 `app/libs/freeRDPCore-release.aar` 与 Tailscale 节点 `app/libs/tsnet.aar`，日常构建无需重编。若需从源码重建：

```bash
bash scripts/build-freerdpcore-aar.sh   # 重编 FreeRDP 引擎 AAR（需 NDK/CMake/JDK 21）
```

tsnet AAR 由仓库内 `tsnet-android/`（Go module，wrapper 源码已入库）经 gomobile 构建，重建使用：

```bash
scripts/build-tsnet-aar.sh   # 产出并回填 app/libs/tsnet.aar + tsnet-sources.jar
```

Go 模块下载通常需要代理（本机实测走 `socks5://192.168.56.1:1080`）。引擎重建需要 NDK 29.0.13113456、CMake 4.1.2、JDK 21；默认 FreeRDP 3.33.1 + OpenSSL 4.0.3，可用 `FREERDP_VERSION` / `OPENSSL_VERSION` 覆盖。

EasyTier 原生库（`app/src/main/jniLibs/arm64-v8a/*.so`）已随仓库提供，日常构建无需重编。仅在升级 EasyTier 时需要重建（Rust stable + `aarch64-linux-android`、cargo-ndk、NDK r28+、protoc）：

```bash
scripts/build-easytier-so.sh   # 按固定 tag 构建并回填两个 .so，自动校验 16KB 页对齐
```

## 目录结构

```
app/          应用模块（Kotlin + Room）
app/libs/     预编译引擎 AAR（freeRDPCore-release.aar）与 tsnet AAR（tsnet.aar）
app/src/main/jniLibs/  EasyTier 原生库（arm64-v8a）
scripts/      构建脚本
docs/         技术设计文档
```

## 权限

APK 仅申请下列权限。引擎 AAR 声明的相机、录音、外部存储与通知权限已在 manifest 中显式移除；tsnet 为用户态实现，不需要额外权限。

| 权限 | 用途 |
| --- | --- |
| `INTERNET` | 连接 RDP 服务器 / tsnet 控制面 |
| `ACCESS_NETWORK_STATE` | 网络状态判断、向 tsnet 注入活动网络信息 |
| `ACCESS_WIFI_STATE` | 网络类型判断 |
| `MODIFY_AUDIO_SETTINGS` | 远程音频播放 |

## 许可证

- 本项目自身代码：[Apache License 2.0](LICENSE)，Copyright 2026 duichuai。
- 引擎 AAR（`app/libs/freeRDPCore-release.aar`）为第三方作品：FreeRDP 核心库与 C JNI 为 Apache-2.0；**`com.freerdp.freerdpcore` 的 Java/Kotlin 客户端代码为 MPL-2.0**（另有 2 个源自 AOSP 的文件为 Apache-2.0）。本项目通过 `scripts/build-freerdpcore-aar.sh` 对 Android 客户端应用了剪贴板 authority、输入处理及悬浮工具栏等补丁，修改说明与对应源码获取方式见 [SOURCE.md](SOURCE.md)。
- tsnet AAR（`app/libs/tsnet.aar`）由 `tsnet-android` Go wrapper 构建，包含 Tailscale/tsnet（BSD-3-Clause）、wireguard-go（MIT）、gVisor（Apache-2.0）、Go 运行时与 gomobile（BSD-3-Clause），详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- EasyTier 原生库（`app/src/main/jniLibs/arm64-v8a/libeasytier_*.so`）为 **LGPL-3.0**，由 EasyTier v2.7.1 源码构建且未修改上游代码；作为独立动态库分发，可按 [SOURCE.md](SOURCE.md) §6 重建替换，条款见 [licenses/LGPL-3.0.txt](licenses/LGPL-3.0.txt)。
- 其余第三方组件（OpenSSL、cJSON、uriparser、SQLCipher、AndroidX、Kotlin 等）的许可证与声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- MPL-2.0 组件的源码获取方式见 [SOURCE.md](SOURCE.md)。

## 商标与免责

- “RDP”“Remote Desktop”等名称与商标归各自权利人所有，本项目仅在描述意义上使用。
- 本项目不以 FreeRDP 名义发布，也不代表 FreeRDP 项目或其贡献者。
- 软件按“现状”提供，不附带任何明示或默示担保；使用风险由使用者自行承担。

## 已知限制

- 仅构建 `arm64-v8a`。
- release 使用固定 release 密钥（别名 `androiddebugkey`，密钥与口令不入库），仅适合侧载/自用，不适合上架应用商店。
- 集成 tsnet 与 EasyTier 后，本地 release APK 约 69MB，其中 `lib/arm64-v8a/libgojni.so` 约 19MB、`libeasytier_ffi.so` 约 17MB、`libeasytier_android_jni.so` 约 18MB。
- 会话页仍使用上游 `TYPE_NULL` 输入连接，手机侧中文输入法不能直接在会话中组词上屏；可使用远端输入法，或通过悬浮工具栏的「粘贴文本」在本地输入后粘贴到远端。
- 若远端为 VirtualBox VRDE，默认只允许单连接，需开启多连接后才能与其他客户端并存。
