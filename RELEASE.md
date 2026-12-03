# Quick Charge v3.1.27 (Shell)

选择性合入上游 `XiaohaoQvQ/QuickCharge` `v3.2.19`–`v3.2.21`（`88cd0e70`..`b67286bc`）中的 8 项高价值稳定性与精确度修复，并移除 `v3.2.22` 同款的刷入期冲突模块关键词误报扫描（严格剔除任何跳浏览器弹窗行为），继续保留全部 Fork 特性（`versionCode: 3012701`）。

## 主要变更

- **壳温真实状态与挂载前真值缓存**：
  - `sd_shell_emul` 仅在 `$rc = 0` 且 `sd_shell_apply` 回读校验 `_sd_sh_ok = 1` 时置 `_sd_emul_ok=1`；WebUI `rewritten()` 在关闭模式下恒返回未改写，并严格校验 `emul_ok === 1`，消除「壳温写不进仍显示已压住」的假阳性。
  - 新增 `sd_zone_real_v` 并在 `sd_spoof_apply` 挂载前按节点缓存 `$SD_RUN/<zone>.real`（`sd_spoof_unlink` 同步清理），使遥测、高温监测与温度墙读回挂前真实温度而非自身写入的伪装假值；清理废弃状态变量与过期文案。
- **电流单位精确判别与持久锁定**：
  - 新增 `sd_i_norm` 替代原统一 `/20000` 猜单位策略：标准 `power_supply` 高值样本（`>50000`）持久化 `$SD_DATA/cur.unit=ua`（保留 1S 80–100W+ 快充安全裕量），小电流读数未锁定时仅在充电态且通过 `bcc_current` 同量级或 `capacity < 85%` 旁证才按 `mA` 放大，彻底消除灭屏待机 / 满电涓流（如 `8000µA`）被误放大成 `8A`；同时 `sd_power_json` 与 `sd_chg_current_v` 协同收敛（`bcc_current >= 50mA` 才采信）。
  - `sd_scr_read_ma` 接入 `sd_i_norm` 按节点白名单（`bcc_*`/`chg_current_max` 等为 mA，标准 `/power_supply/` 为 µA）换算，避免 `50mA` 涓流被当成 `50000mA`。
- **UFCS / PPS 提流接管与单位持久化**：
  - `sd_uf_read` 将高阈值收紧至 `>12000` 并持久化 `$SD_DATA/ufcs.unit=ua`，避免后续低档 `force_val` 在重启或重进后误判单位；`action.sh reset` 同步清理 `ufcs.unit` 与 `cur.unit`。
  - `sd_uf_engage` 接管瞬间立即调用 `sd_scr_release` 释放亮屏 FCC 占用，不再等下一轮 `scr_tick`。
- **电池伪装覆盖层重构与相对掉功率诊断**：
  - `action.sh batt` 开关后（在 `overrides_off=0` 时）自动卸载并重建配置覆盖层；`action.sh check` 增加电池实时电流原始读数与单位诊断行。
  - `sd_pwr_drop_watch` 掉功率改为相对折半触发（`prev >= 12W && pb <= prev / 2`），并在「掉功率」与「输入降档」日志中附带 `vote=<fv>/<fa> fcc=<val> lease=<on|->` 快照以便排查。
- **安装体验优化**：
  - 移除 `customize.sh` 中对“疑似冲突模块”关键词的刷入期扫描提示，避免误报干扰；保持零额外跳转弹窗。

## 发布产物

- `QuickCharge-v3.1.27.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
