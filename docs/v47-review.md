# v47：通话接入与短信结果修正

日期：2026-12-04。交付为模块 v11 / phh v47，Iwlan v13 和 MinQns v1 保持原版本。

## 对照项目

| 项目 | 阅读位置 | 本项目采用的改动 |
|---|---|---|
| [vowifi-ims](https://github.com/jiang551518/vowifi-ims/tree/524dec7) | `android/imsservice/` 的 `VoWifiMmTel.java`、`VoWifiSms.java`；`core/ims/ua.go`、`sms.go` | 按接入技术维护能力、Android 通话音频、REGISTER 状态与 SMSC 结果分别处理 |
| [VoAny](https://github.com/pccr10001/VoAny/tree/997e1d5) | `VoAnyLib/` 的 `sms/SmsCodec.java`、`sms/SmsSession.java` | 区分 SIP 接收与 RP 确认、分开处理送达回执、检查 RP 长度和原因字段 |
| [VoWiFiX](https://github.com/iniwex5/VoWiFiX/tree/01e5df5) | `CarrierConfigHook.java`、`efs-tool/vowifix_efs.c` | 对照现有 WFC 配置；本轮不引入 Hook、EFS/NV 写入或原生 IMS 替换 |

这些项目用于定位现有实现与接口约定的差异。本次修改直接写入现有 phh 衍生代码，未引入它们的源文件、依赖或二进制。

## 已修正的问题

### 语音能力与音频接管

原代码报告 IWLAN 注册，却只处理 LTE 能力请求。目标手机日志中的请求是“开启 IWLAN VOICE、关闭 LTE VOICE”，原实现因此把 VOICE 从掩码中清除，仅留下 SMS。

v47 只维护 IWLAN 的 VOICE/SMS 配置，LTE 请求不改变该配置；能力查询返回对应接入技术的实际配置。未注册时报告空能力，注册成功后报告已启用能力。应用处理通话音频，使用目标框架的 Android 音频处理接口通知 Telecom。紧急号码、未注册或语音关闭时不由软件 IMS 接管。

### 注册生命周期

原代码在 SUBSCRIBE 的任意响应后报告注册成功，REGISTER 完成却没有 SUBSCRIBE 响应时又无法报告就绪。v47 以 REGISTER 200 为成功依据，SIP 临时响应继续等待；reg-event 订阅独立记录结果。连接释放立即撤销可用能力，刷新失败由既有重连路径处理。

### 短信结果与地址

- SIP 200/202 之后等待短信中心 RP-ACK；RP-ERROR 返回其实际原因码。
- 使用独立 RP reference，避免并发短信的 Android messageRef 重复覆盖事务；各事务只回报一次结果。
- SIP 拒绝、写入失败、断线或等待超时结束挂起请求，不自动重发或转蜂窝。
- RP-ERROR 的原因在长度字节之后；旧代码误读长度为原因。长度不足的 RP 消息被拒绝。
- RP-ACK 是提交确认，不再伪造两字节 PDU 作为送达回执。收到真实 SMS-STATUS-REPORT 时调用状态回执接口。
- 收信确认采用收到的 RP reference，避免误用框架传回的 TP messageRef；框架拒收时发送 RP-ERROR。
- SMSC 字段完整解码后再处理号码，保留奇数位 BCD 填充和国际号码标志；SMSC SIP 域名不再当作号码编码。

协议依据：[Android MmTelFeature](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/telephony/java/android/telephony/ims/feature/MmTelFeature.java)、[Android ImsSmsImplBase](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/telephony/java/android/telephony/ims/stub/ImsSmsImplBase.java)、[3GPP TS 24.011](https://www.etsi.org/deliver/etsi_ts/124000_124099/124011/15.03.00_60/ts_124011v150300p.pdf) 第 7、8 节。

## 验证与范围

编译和签名校验通过；完整补丁可从上游 `c180bdff810880d8f75f5dda70e6bcbee6991e9e` 还原本次构建源码。沿用现有 8 项检查，仅更新原有载荷检查中的 APK 校验值，没有新增测试用例。

v47 发布时尚未安装，随后已安装并升级到 v48；当前实机验证见 [模块检查记录](module-review.md)。实际接打电话、双向音频、短信投递与长时间注册仍待确认。RP-ACK 确认短信中心接受，不代表收件人已收到，也不证明账户已计费。

2026-12-04 此次修改前的原生链路对照：原生 IMS/IWLAN/QNS 绑定成功，WFC 启用且已请求 IWLAN VOICE，但 VOXI 未注册。恢复软件方案后取得 3590 秒注册租约。该结果不验证 VoWiFiX 的基带补丁；本版也未增加新机型或新运营商的兼容性承诺。
