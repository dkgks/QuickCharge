# Quick Charge v3.1.26 (Shell)

选择性同步上游 `XiaohaoQvQ/QuickCharge` `v3.2.12`–`v3.2.18`（`3b0bd3fb`..`441fcdba`）中的高价值修复与诊断增强，剔除会破坏 Oplus `/proc/shell-temp` 写入、绕过 UFCS 高温熔断或导致 `mksh` 32 位溢出的上游缺陷，继续保留全部 Fork 特性与 RMX5200 实机闭环校验（`versionCode: 3012601`）。

## 主要变更

- **温区伪装清单撤销与热源隔离（P0）**：
  - `sd_spoof_apply` 将实际挂载节点落盘到 `run/spoof.<scope>.list`，`sd_spoof_clear_scope` 按清单精确卸载（修复 `core` 命中兜底温区后卸载不掉的隐患），`action.sh` 单组关闭后按状态重挂仍启用的另一组作用域，同时保证 `hot_cutoff`、关闭模式与拔线撤回不被重挂破坏。
  - `noncore` 作用域排除 PA / WiFi 等热源保护温区（`sd_zone_is_hot_load`），并在诊断样本中标注 `热源跳过`。
- **UFCS / PPS 提流稳定性与卸载安全收口（P0/P1）**：
  - `uninstall.sh` 统一 GPLv3 开源头并在清理数据前读取 `run/ufcs.lease` 释放残留 `force_active=1` 并按原值上限恢复 `force_val`（保留 `/proc/shell-temp` 不归零，避免低温限流）。
  - `sd_uf_release` 改为先回读 `force_val` 再清 `force_active=0`，防止清零激活位同时擦掉票值导致跳过恢复。
  - 新增 `sd_uf_vusb_ok`（仅在可读入电压低于 `4V` 时静默跳过，不阻断无电压节点机型）、分层退避（握手 `<800mA` 为 `20s`，不可读为 `120s`，软退避日志 `600s` 节流）与被系统抢票 `60s` 冷却，以及在安全/在位/温控校验之后的 2 拍 `unknown` 协议抖动容忍。
- **并发锁、读数精度与脚本安全加固（P0/P1）**：
  - `sd_state_set` 升级为基于 `.state.lock/pid` 的 PID 存活与 TOCTOU 宽限锁（兼容 Toybox `sleep` 与 C 守护锁协议），失败时不再污染内存缓存并向调用方透传错误。
  - 修复 `sd_chg_input_v` 小电流涓流（如 `14000µA`）在 `raw_imax >= 100000` 驱动上被误放大成 `14A/70W` 的问题；`sd_scr_apply` 增加上界回读校验并在单位错配时还原原值，`_sd_curr_unit` 补充 `step_charging_current`。
  - 修复 `sd_umount_module_mounts` 空变量通配、`sd_usb_present` 补 ColorOS `$SD_OPLUS_USB` 回退、`sd_scr_node` / `sd_cool_node` 5 分钟负缓存 TTL、`sd_transform` 不可读返回 `skip(2)`、`sd_hz_readpair` 去掉非引号 heredoc 展开、`action.sh reboot-safe` 全状态重置、`sd_state_load` 清空遗漏字段、`sd_state_dump` 归一 `log_level`、裸 `date +%s` 安全封装及 `sd_desc_text` 局部变量声明。
- **新增诊断功能（P2，重写排雷）**：
  - `_sd_pause` 2 秒切片新增 32 位 `mksh` 安全算术与支持双电芯 `vpack` 的 `sd_pwr_drop_watch`，记录「掉功率」「功率恢复」与「输入降档」事件（`30s` 节流）。
  - `action.sh check` 新增输入电压 / 实测电流 / 端口上限三元组检查（优先读取 `$SD_OPLUS_USB/current_max`）。
- **测试覆盖**：扩展 `tests/cool-unit.sh`、`tests/ufcs-unit.sh` 与 `tests/state-unit.sh` 并全部接入 CI。

## 发布产物

- `QuickCharge-v3.1.26.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
