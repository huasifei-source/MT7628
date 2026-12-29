# QModem 补丁维护

在 OpenWrt 根目录操作。QModem 继续跟踪 `FUjr/QModem` 的 `main` 分支，本次核对基线为 `cf4185da37e4b4c55d91508b359baaccb0ed8a86`（3.4.0_rc3）。

## 更新和构建

```sh
./scripts/feeds update qmodem
./scripts/feeds install -a -p qmodem
./cool
```

`./scripts/feeds update qmodem` 和 `update -a` 在拉取前撤回工作树里的本地补丁，拉取后在生成索引前重放。首次克隆也会自动应用。上游新增包时用第二条命令补齐链接。日常编译直接运行 `./cool` 即可，它会检查并补打缺少的补丁。只编单包时可以先运行 `./scripts/qmodem-patches apply`。

`git -C feeds/qmodem status --short` 会显示已应用的修改。拉取失败时脚本会尝试在原版本恢复补丁。补丁冲突时会输出补丁名和 feed 提交号，返回失败。先查看 `git -C feeds/qmodem diff` 并保留自己的改动。沿用旧工作区时，如 feed 中还留有原来复制的整文件，可先把旧 feed 移到仓库外备份，再执行上面的更新和安装命令。

## 增删和调整补丁

1. 运行 `./scripts/qmodem-patches revert`，用 `git -C feeds/qmodem status --short` 检查剩余改动。修改某个补丁时，可以只用 `git -C feeds/qmodem apply ../../patches/qmodem/文件名.patch` 加载它。
2. 在 `feeds/qmodem` 修改并测试。先检查所选文件没有混入其他改动，再回到 OpenWrt 根目录生成差异。例如只改频段显示时可以运行以下命令。

   ```sh
   git -C feeds/qmodem diff -- application/qmodem/files/usr/share/qmodem/vendor/quectel.sh > patches/qmodem/130-quectel-lte-band.patch
   ```

3. 每个补丁独立基于上游生成，按编号排序，同一文件的不同补丁要避开彼此的上下文。先运行 `./scripts/qmodem-patches apply`，再用 `revert` 和 `apply` 检查往返，用 `git -C feeds/qmodem diff --check` 检查结果。只提交 OpenWrt 仓库中的补丁和相关文件。

脚本用 `git apply --check` 正反向判断是否已应用。上游完整包含相同差异时会跳过，撤回时也会保留上游内容。不同写法的等效修复或只合入一部分的修复仍需人工核对，确认后删除对应补丁或只保留剩余差异。

## 本地功能与上游核对

| 补丁 | 保留的功能 |
| --- | --- |
| 100、110 | FG132 的 0112 QMI、0118 ECM 识别以及 EG800AK 的 ECM、RNDIS 配置 |
| 120 | A7670E 的 USB 端口、自动拨号、IP 查询、带空格的十进制 IPv6 和电压单位 |
| 125 | SIM7600A、SIM7600A-H 按型号识别并通过 QMI 拨号。A7605C 等 SIMCom 模块按完整地址字段判断是否需要重拨，排除全零地址和 IPv6 片段 |
| 130 | RM500U-EA 在 LTE 模式下显示实际频段 |
| 140 | 在排队和执行两个阶段防止旧移除事件误禁用重新枚举的设备 |
| 145 | modem_scanc 一次写入扫描请求，避免服务端关闭连接导致开机扫描返回 141 |
| 150、155 | 严格校验 CGPADDR 的 IPv4 字段，结合驻网、PDP、实际网口和路由判断 EC20/EC20F 状态。普通 AT 查询失败时检查双栈 netifd 接口、委派前缀及数据设备 |
| 160 | 使用新版 `CONFIG_PACKAGE_qmodem_INCLUDE_vendor-qmi-wwan` 判断双驱动内置时的厂商 QMI 启动顺序 |
| 165 | 移远 `qmi_wwan_q` 仅对 `2c7c:0125`（EC20 MDM9X07、EC25、EG25）按 `ff/ff/ff` 匹配，并跳过双端点 DIAG，避免在 RNDIS 模式下把移位串口当成 QMI 网卡。其他产品 ID 保持上游规则 |
| 170 | 拨号准备阶段区分无可用网口、多网口冲突和设备消失。重复原因只记录一次，沿用现有的 300 行日志清理逻辑，保持多网口时等待的行为 |
| 175 | 仅对 L2 数据模式（RNDIS/ECM/NCM，且 `protov6=dhcpv6`）设置 `sourcefilter=0`，在 `extend_prefix=1` 时启用 `odhcpd` 的 `ndp=relay`（WAN 侧 `ndproxy_routing=0`）并先重载 `odhcpd` 再拉起 IPv6 接口，卸载或切模式时按归属安全清理；不影响 QMI/MBIM/MHI/MTK PCIe 与纯 IPv4 拨号 |
| 180 | 按 `SIMCOM_SIM7600CE-L1S` 匹配 QMI 模组。自动 APN 双栈拨号时检查并按需修正所选 CID 的 PDP 类型。锁频页通过 `AT+CNBP?` 读取 UMTS B1/B8 和 LTE B1/B3/B5/B8/B38/B39/B40/B41，提交时保留其他制式掩码 |

上游 `d25cb5e` 已支持无引号地址、逗号分隔的双栈地址及 16 字节十进制 IPv6，保留该解析流程。`fa92394` 将 USB 白名单限制到 AT 接口，保留网卡独立发现及语音端口分离。`5c724b2` 已处理扫描任务的先后顺序，仍需 140 处理设备已经回到同一插槽后才收到移除事件的情况。

### SHF285 上的 SIM7600CE-L1S

SIM7600CE-L1S 与 SIM7600A-H 可使用相同的 USB ID，依靠 `AT+CGMM` 区分。更新型号表后须让 `modem_scand` 重新加载并扫描。确认 `qmodem.<槽位>.name` 为 `simcom_sim7600ce-l1s`，再检查锁频页。该型号的 `CNBP` 第二项包含全部 LTE 位，第三项是 TD-SCDMA。网页只显示型号支持的频段。

双栈使用 `pdp_type=ipv4v6`，默认 CID 为 1。自动 APN 下，单独传入 `quectel-CM-M -4 -6` 会沿用模组已保存的 PDP 类型。若日志中 profile 为 `IPV4`，且 IPv6 报 `call_end_reason_type=2`、`call_end_reason_verbose=231`，先检查 `AT+CGDCONT?`。180 在启动 QMI 前核对型号，保留已有 APN，将单栈 PDP 改为 `IPV4V6` 并回读。已是双栈时不重复写入，手工 APN 仍由拨号程序处理。

验证时检查 `ifstatus 1_1`、`ifstatus 1_1v6`、`ip -6 route`，分别测试 IPv4 和 IPv6 公网连通性。接口名随槽位或别名变化。实测 `SIM7600M11_V1.1` 在双栈已通时 `AT+CGPADDR=1` 仍可能只返回 IPv4。
