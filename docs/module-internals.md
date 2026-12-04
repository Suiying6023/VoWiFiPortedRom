# KernelSU 模块维护说明

v12 将 Iwlan v13、phh v48、MinQns v1 安装为 `system_ext/priv-app`，用于 K50U / HyperOS 移植包 / API 37。
当前验收范围为注册维护与短信通道，接打电话仍有用户报告的失败。

## 组件与来源

| 组件 | 包名 | 职责 |
|---|---|---|
| Iwlan v13 | `com.google.android.iwlan` | ePDG 隧道与 IMS 数据网络 |
| phh v48 | `me.phh.ims` | 按卡槽绑定订阅、SIP 注册和短信处理，含实验性语音路径 |
| MinQns v1 | `com.voxi.minqns` | 向框架声明 IMS 使用 IWLAN |

三个 APK 的 SHA-256 记录在源码 `code/module/payload.sha256`。
保持独立 UID 可以区分两类 IPsec SA，并支持分别恢复组件。
phh 完整源码补丁基于 `phhusson/ims` 的 `c180bdf`，可直接应用后得到本次构建源码。
构建使用 `code/build/AndroidManifest.xml` 写入 APK 版本和权限；`SCHEDULE_EXACT_ALARM`
同时包含在 manifest 和 priv-app 白名单，避免系统开机权限校验失败。

## 安装与启动

从 KernelSU 管理器安装 ZIP 后重启。特权权限由开机扫描决定。
`customize.sh` 禁用旧 `phhimspriv`、`iwlanpriv` 模块，保留目录供恢复；不会移除 `imsfix_cn`。
原厂 IMS 的来源取决于当前 ROM 和模块状态，2026-12-04 的目标设备已不含 `imsfix_cn`。

`service.sh` 等待系统启动和 carrier cache 出现，再逐份检查提供方和 WFC 覆盖键。
`carrier-config.sh` 同时验证包名、类名、值与唯一性；缺键或错误值会修复，完整正确的缓存保持原样。
每份缓存首次编辑前保存 `.bak.vowifi_stack`；不支持的结构拒绝写入。
中国大陆运营商（MCC 460）和无法识别的缓存保留原厂 IMS，并清除旧模块提供方引用。
其余有效 PLMN 注入本模块；WFC 按订阅 `_id` 更新，卡槽 `sim_id` 只用于判断卡是否激活。
更新同时检查常规与漫游 WFC 设置。非 MCC 460 的判断用于选卡，不能识别 SIM 卡硬件类型。
缓存发生变化且所有卡均无通话时，脚本重启电话进程以加载配置。

模块为三个包添加 deviceidle 白名单，并恢复 `/data/local/tmp` 下的诊断脚本。
日志位置为 `/data/local/tmp/vowifi_stack_boot.log`。

## 看门狗

模块附带并启动看门狗，每 120 秒检查一次：

- 所有 SIM 均空闲且 WiFi 有地址时，才允许恢复；状态未知同样禁止操作。
- 没有活动的非 MCC 460 SIM，或无法读取订阅状态时，健康检查返回 WAIT，不启动故障恢复。
- 恢复前重新读取通话状态，避免使用几秒前的快照。
- 注册期限取自当前进程的实际授权事件。重复读取旧日志不会刷新时间戳。
- 悬空策略等 BAD 状态仍检查租约过期，避免它们永久遮蔽注册恢复。
- 暂时丢失监听先复查；存活进程用 `kill` 退出并由 IMS 绑定拉起，进程已不存在时启动 `PhhImsService`。每次恢复后至少冷却 900 秒。
- 文件锁限制为一个实例；自身日志限制约 64 KiB。

`phh_last_grant` 保存真实授权事件的 epoch 秒数。看门狗重启且当前日志里没有事件时，
先给当前进程一个观察窗口；之后持续跟踪事件。日志与时间戳不纳入普通清理。
闹钟 dump 包含历史记录，因此 `alarm_refs` 只是线索，不当作正在排队的刷新闹钟数量。

可在模块目录创建 `watchdog.disabled`，下次启动不再启动看门狗，升级时保留这一选择。
此文件不主动停止已经运行的实例。

## SIP 连接与生命周期

TCP 连接超时为 10 秒，注册握手读取超时为 15 秒；注册成功后取消读取超时。
连接 I/O 失败或注册未成功时，清理本次资源并尝试下一个运营商下发的 P-CSCF，
按远端地址族选择本地地址。缺少 P-CSCF 时等待网络属性更新。

网络回调按到达顺序处理，连接使用回调携带的网络属性。旧连接的消息和读取线程
不会接管新连接；服务解绑时注销网络请求、关闭已接收连接并释放 IPsec 资源。
刷新闹钟在连接断开时重建连接，双卡情况下采用较短的刷新间隔。

## 通话与短信处理

语音与短信能力按 IWLAN 的启用/禁用请求维护，LTE 请求不再清除 IWLAN 语音。
能力查询只返回已配置的 IWLAN 能力；REGISTER 成功后报告可用，连接释放时清空可用能力。
注册成功不再等待 reg-event SUBSCRIBE，后者的临时响应或拒绝不会误报注册成功。
通话媒体由应用处理，v48 在拨出 `start()` 或接听 `accept()` 时通过目标框架的
`setCallAudioHandler(AUDIO_HANDLER_ANDROID)` 告知 Telecom，不在空闲注册时调用。
未注册、语音未启用或紧急号码不由软件 IMS 接管。通话媒体的实际双向音频仍待实机确认。

外发短信使用独立的 8 位 RP reference 匹配短信中心结果，保留 Android messageRef 用于框架回调。
SIP 2xx 后等待 RP-ACK；RP-ERROR、SIP 拒绝、连接释放或 120 秒无结果时回报失败，不自动重发。
RP-Cause 按长度字段解析；截断的 RP 消息会被拒绝。RP-ACK 不再生成假的送达回执，
真实 SMS-STATUS-REPORT 才走状态回执接口。收信确认使用保存的 RP reference。
SMSC 十六进制字段在提取号码前完整解码，保留奇数位号码的填充位和国际号码属性。

实现对照与协议依据见 [v47 代码审查](v47-review.md)。

## WiFi 省电守卫

v10 收录此前设备运行包中的 `wifi_ps_off.sh`，由 `service.sh` 启动，
每 300 秒执行 `iw dev wlan0 set power_save off`。卸载时停止进程并恢复省电模式。
`call_trace.sh` 未包含在发行包中。

## 验证记录

2026-11-19：phh v45 实机完成注册、3590 秒租约刷新和看门狗恢复；联通卡 NR_SA
与英国卡 IWLAN 同时在线，状态为 1 个已建立连接、1 个监听、0 项悬空策略。
该次强制重建 IWLAN 后由看门狗重启 IMS 才恢复，未完成同进程网络更换的验收。

2026-11-20：v46 完成源码审查、编译、APK 签名校验和模块打包校验，完整补丁可还原构建源码。
本版修正订阅 ID 误读、错误卡槽回退、网络事件顺序、服务退出清理和 APK manifest 版本。
本轮未连接目标手机，因此发布为预发布版本。

2026-12-04：v47 完成源码补丁还原校验、APK 编译与签名校验、现有检查和模块打包校验，
以预发布版本提供，随后进入下述非计费实测。

2026-12-04 非计费实测：v47/v48 安装更新后注册成功，授权 3590 秒、Voice/SMS 均为 true；
系统报告 Wi-Fi Calling 可用。断开 IWLAN 后能力变为 false，ePDG 期间出现 3 次 IKE_INIT_TIMEOUT；
手动重启 IMS 后恢复，未通过同进程自动恢复验收。v48 修正音频回调时机，未再出现空闲 no Call 日志。
现有 8 项检查通过，15 项设备本地模拟协议检查通过；没有向运营商发送短信或拨打电话。
模块 v12 已通过 KernelSU 安装，当前运行 v48 更新 APK 和新版诊断/看门狗脚本；
priv-app 底座已暂存，待下次正常重启生效。本轮未验证整机重启。
最新范围与剩余问题以 [模块检查记录](module-review.md) 为准。

## 检查与卸载

```sh
su -c 'sh /data/local/tmp/phh_status.sh'
su -c 'sh /data/local/tmp/test_cc_injection.sh'
```

第二条只在临时副本上验证注入、幂等性和缺键修复，不编辑正在使用的缓存。

历史通话记录只能说明当时的呼叫路径；本次没有重放呼叫或核验设备上是否仍有诊断脚本。`voip=false`和日志中缺少INVITE分别是框架与捕获窗口的线索，结合实际IMS服务和完整日志判断，不能单凭一项推广为所有语音失败原因。

正常卸载应通过 KernelSU 管理器触发 `uninstall.sh`，以还原配置备份、移除白名单并停止看门狗。
早期备份可能已经包含本模块的值；还原时会去除这些引用，避免卸载后仍绑定已不存在的提供方。
直接删除模块目录会绕过恢复步骤。回滚到旧独立模块时，需要按原来的启用状态恢复它们并重启。

本模块不设置 APN、ePDG 地址或蜂窝数据漫游开关；会为选中的非 MCC 460 订阅启用 WFC 和 WFC 漫游，设为 WIFI_ONLY。
卸载恢复 carrier cache，订阅数据库中的 WFC 偏好可在系统设置中调整。
保号以账户的有效活动记录为准，见 [保号与维护](maintenance.md)。
