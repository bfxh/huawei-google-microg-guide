# 华为 HarmonyOS 免 root 用上谷歌服务 —— 一份实测记录

面向对象：手上是**国行华为 / 荣耀（HarmonyOS 4.x，非 NEXT）**、想在不 root、不解锁 Bootloader、不刷机的情况下使用依赖 Google 服务（GMS）的应用的人。

这份文档不是教程聚合，是一次**完整排障的实测记录**：每一步都有可复算的读数，凡是没验证的都明确标「未证」。

---

## 一句话结论

**能装、能认证、能收推送；但 microG 不能帮你注册谷歌账号，且依赖 Play Integrity 的应用（银行、部分游戏、部分社交）注定失败。**

## 三十秒看强弱

| | |
|---|---|
| ✅ 成立 | 免 root 安装 microG **华为专用 `-hw` 变体**；设备 checkin 成功并产出 Android ID；自检三项（注册设备 / 云端消息推送 / 设备认证）全绿 |
| ⚠️ 打折 | 没有官方 Play 商店，用 FakeStore 或第三方商店代替；Google 定位类 API 不完整 |
| ❌ 不成立 | **注册新谷歌账号**（Google 禁止在嵌入式 WebView 里创建）；Play Integrity / 设备认证类强校验（银行类直接拒）；个别应用的 Google 登录报 `SERVICE_INVALID` |
| 🚫 别碰 | 任何"一键在 WebView 里注册谷歌账号"的第三方 APK —— 来路不可校验，且是在绕 Google 的反滥用闸门 |

---

## 1. 为什么必须先分清 HarmonyOS 版本

HarmonyOS **NEXT（5.0+）不再兼容 APK**，这条路整体作废。HarmonyOS 4.x 仍可直接安装 APK，才有下文。

自查：

```bash
adb shell getprop ro.product.model            # 机型，例：MNA-AL00 = P60 Pro
adb shell getprop ro.build.display.id         # 例：MNA-AL00 4.2.0.225(C00E183R2P7)
```

> 🔴 注意一个坑：同一台机上 `ro.build.version.emui` 可能报 `EmotionUI_14.2.0`，而 `ro.build.display.id` 报 HarmonyOS 4.2。microG 上游 issue 把「EMUI 14.2」和「HarmonyOS 4.2」当作**两个不同结果档**（passkey 那项就是），所以别拿其中一个推断另一个。

## 2. Windows 侧：adb 看不见华为，多半不是驱动没装

这是本次排障最耗时的一段，现象很有欺骗性：**设备管理器和 `Get-PnpDevice` 都显示 "ADB Interface / OK"，但 `adb devices` 是空的。**

三档判据，按顺序排查：

| 读数 | 含义 | 处置 |
|---|---|---|
| `pnputil /enum-devices` 里 `MI_0x` 的 ADB 接口状态 = **已停止** | 手机上 USB 调试没开（或被系统回收） | 手机上开调试；华为还要先开「在仅充电模式下允许 ADB 调试」再开关一次「USB 调试」 |
| 接口 OK，但 `DriverInfPath=winusb.inf` 且 `DeviceInterfaceGuids` **为空**，adb server 日志里**零次 USB 枚举** | 驱动绑上了，但没挂 adb 要的"设备接口标签" | 见下 |
| 接口 OK、标签值也在，`adb devices` 仍空或 `offline` | **手机端 adbd 不服务** | 别再动电脑：亮屏解锁、开关一次 USB 调试 |

读标签的精确姿势（`Get-PnpDevice` 的 `Status` 会骗人，要读属性）：

```powershell
$i='USB\VID_12D1&PID_107D&MI_02\<实例号>'
foreach ($k in 'DEVPKEY_Device_DeviceInterfaceGuids','DEVPKEY_Device_ClassGuid',
                'DEVPKEY_Device_DriverInfPath','DEVPKEY_Device_HardwareIds','DEVPKEY_Device_CompatibleIds') {
  $v = (Get-PnpDeviceProperty -InstanceId $i -KeyName $k -ErrorAction SilentlyContinue).Data
  "$k => " + ($v -join ' | ')
}
```

判读参考（本次实测值）：`DeviceInterfaceGuids` 为空 + `DriverInfPath=winusb.inf` ⇒ 缺标签；`CompatibleIds` 里应当有 `USB\MS_COMP_WINUSB`、`USB\Class_ff&SubClass_42&Prot_01`（ADB 接口的标准兼容 ID，也是 INF 认领它的依据）。

**为什么两家官方驱动都救不了你**（这条值得记，省得重复下载）：

- Google `usb_driver_r13`：目录文件签名 Valid（`CN=Google LLC`），但 INF 内 **64 条硬件 ID 全是 `VID_18D1`（Google 自家），`VID_12D1` 出现 0 次**，也没有 `Class_ff` 泛用条目 ⇒ 装进驱动库也不会绑定你的设备。
- 华为 HiSuite（安装包签名 `CN="Huawei Technologies Co., Ltd."`）：里面的 `hw_goadb.inf` **确实**写了正确的标签 `HKR,,DeviceInterfaceGUIDs,0x10000,"{F72FE0D4-CBCB-407d-8814-9ED673D0DD6B}"`，但它是 2016 年的包，硬件 ID 只列了 `PID_0C01/1035/1038/1050/1057/105D…`，**不含新机型复合模式的 `PID_107D`**；它自己的 `driverinfo.xml` pid 白名单从 `107C` 直接跳到 `1080`。⇒ 官方工具对这批机型不装 ADB 驱动。

最小修复（新增一个值、单点删除即回滚；值来自上面两个官方 INF，不是我编的）：

```powershell
# 需管理员；先跑非提权版本拿到 ACL 读数，确认是被拒而不是没执行
reg add "HKLM\SYSTEM\CurrentControlSet\Enum\USB\VID_12D1&PID_107D&MI_02\<实例号>\Device Parameters" `
        /v DeviceInterfaceGUIDs /t REG_MULTI_SZ /d "{F72FE0D4-CBCB-407d-8814-9ED673D0DD6B}" /f
pnputil /restart-device "USB\VID_12D1&PID_107D&MI_02\<实例号>"
```

补完 `adb devices` 立刻出设备。回滚就是 `reg delete` 同名值 + 再 restart 一次。

> 局限要说清：值挂在**具体实例路径**上，换 USB 口或复合配置变化导致实例号改变时需要重补。

## 3. 装什么：认准 `-hw` 变体，包名必须是 `com.google.android.gms`

microG 的**官方 GitHub Release 就带华为专用变体**（从 `v0.3.14` 起持续发布），两个组件都要：

| 文件 | 组件 |
|---|---|
| `com.google.android.gms-<code>-hw.apk` | microG Services（顶替 GMS 框架，约 95 MB） |
| `com.android.vending-<code>-hw.apk` | microG Companion / FakeStore |

安装前**必须**做三道校验，缺一不可：

```bash
sha256sum *.apk                      # ① 对 GitHub API 的 assets[].digest
gpg --verify *.asc *.apk             # ② 离线私钥签名（key 指纹 22F7 96D6 … F3E0 8422）
openssl pkcs7 -inform DER -in <包内 META-INF/CERT.RSA> -print_certs | openssl x509 -noout -fingerprint -sha256
```

第三条最有价值：**包内 Android 证书**是 `C=DE, O=NOGAPPS Project`（microG 前身），2012 年生成、2037 年到期，且**两个包同一把**。伪造它需要那把离线私钥，比"文件和签名同一台主机发出来的"这一环硬得多。

安装顺序：先 gms 后 vending；`adb install` 即可，实测 HarmonyOS 4.2 的纯净模式不拦 sideload。

## 4. 「装了却用不了」的头号成因：改名包

社区流传的教程里有把 Services 装成 **`org.microg.gms`** 的做法（证书仍是官方那把，签名没问题）。但 **GMS 客户端是按包名 `com.google.android.gms` 查找并绑定服务的**，改名包接不到任何绑定 ⇒ 现象就是"东西都在、就是不好使"，而且它的账号入口还活着（会注册一个 `type=com.google` 的 Authenticator，看起来像成功了）。

一条精确的自查（**注意别数错**）：

```bash
adb shell pm list packages -a | grep -E "com.google.android.gms|org.microg.gms"
# 只有 org.microg.gms = 中了这个坑
```

## 5. 别用 `content query` 判断 checkin 成没成

`content://com.google.android.gsf.gservices` **裸查返回空集是正常现象** —— 该 provider 需要客户端传 `queryArgs`（一批 key 哈希），命令行拿不到参数。判断 checkin 看 microG 设置页里的「注册设备」段：`状态`、`Android ID` 才是依据。

（我自己在这里翻过车：拿空游标推成"没 checkin"，靠**对照组**才拆穿 —— 乱写的 authority 报的是 `Could not find provider`，与 `No result found.` 是两种信号。判据要做差量对照，别只看一个读数。）

## 6. 账号：只能登录已有，不能创建

这是本文档被问最多也最容易误导人的一段，直说：

- microG 的「添加账号」= **登录已存在的 Google 账号**。它**没有注册功能**，也**不可能有**。
- 在它的内嵌 WebView 里走注册流程，Google 会回「**抱歉，我们无法创建您的 Google 账号。**」—— 这是 Google 对非受支持浏览器环境的**策略性拒绝**，与你的安装是否正确无关（本次实测：WebView 页面正常加载、`accounts.google.com` 返回 302 且 `ssl_verify_result=0`、logcat 按 microG 进程 PID 过滤后**零网络与认证异常**）。
- **微软 / Outlook / Hotmail 邮箱不是 Google 账号**，只能在注册表单里当恢复邮箱，不能拿来登录。
- 正确顺序：在**真浏览器**（电脑 Chrome/Edge，或手机上的华为浏览器/夸克这类独立浏览器，它们有完整 cookie 容器和安全组件）完成注册 → 回 microG 登录已有账号（登录这一步 Google 允许走 WebView）。

> 关于"做个壳子绕过"：把 WebView 伪装成受支持浏览器去穿过这个闸门，本质是绕平台的反滥用控制，**这份文档不提供，我也不建议**——后面还有手机号验证、风控等级、passkey 要求，失败得更难看，而且换来的账号状态不稳。

## 7. 已知失效面（一手 issue，非本机复现）

| 现象 | 出处 |
|---|---|
| X 不弹 passkey 登录（EMUI 14.2 / 15 档） | [#3927](https://github.com/microg/GmsCore/issues/3927) |
| 签名欺骗已过，个别应用 Google 登录仍 `SERVICE_INVALID` | [#3874](https://github.com/microg/GmsCore/issues/3874) |
| YouTube 播放约 1 分钟后中断 | [#3844](https://github.com/microg/GmsCore/issues/3844) |
| 银行 / 风控类直接拒（Play Integrity） | [#3920](https://github.com/microg/GmsCore/issues/3920) |

最后一条是结构性的，microG 补不上。

## 8. 还原

```bash
adb uninstall com.google.android.gms
adb uninstall com.android.vending
```

不动系统分区、不 root，卸载即回到原状。注册过的应用侧授权随账号一起失效。

---

## 这篇文档的缺点（自陈）

1. **单机样本**：所有"成立"都来自一台 P60 Pro / HarmonyOS 4.2.0.225，未经多机型复跑。
2. **passkey 档未实测**：本机 prop 报 `EmotionUI_14.2.0`，正落在 #3927 的失效档附近，但没做完验证。
3. **FCM 真实投递未验**：自检显示推送「开」，但当时 `0 个应用已注册`，端到端投递没跑通就算不得证据。
4. **注册环节只给结论没给绕法**——因为不该给。

## 相关项目

- microG：<https://github.com/microg/GmsCore>
- 华为免 root 去广告（方向相反的工具，只关不开）：<https://github.com/rddmwmddr/android-ad-cleaner>
