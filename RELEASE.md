# Quick Charge v3.1.18 (Shell)

整合上游 `v3.2.1` 壳温回读校验与功率归因诊断，保留单文件 `lib/qc.sh`、旧版 `state.conf` 兼容性及本分支全部优化（`versionCode: 3011801`）。

## 主要变更

- **壳温三路匹配与回读确认**：
  - `sd_shell_is_shell_type` 统一按不区分大小写的 `*shell*` 匹配壳温传感器（兼容 `shell_front` / `shell_frame` / `shell_back` / `shell-back` 等），并在 `sd_zone_scan` 重扫时同步刷新。
  - 新增 `sd_shell_reads` / `sd_shell_verify`（最热一路与目标温差 `≤2℃` 判定压住）以及 `run/shell.state` 状态落盘；目标未变且上次成功时抽查回读，被外部服务改回则自动重写。
  - `/proc/shell-temp` 新增 `idx` / `name` / `plain` 格式自动探测并缓存至 `run/shell.fmt`（关闭时仍不写 `0`，交还驱动）。
- **`cool_down` 5 态归因与日志增强**：
  - 新增 `sd_pwr_cause`（`spoof_off` / `ok` / `low_power` / `spoof_failed` / `thermal`），`sd_cool_tick` 保持严格只读并按 `(档位, 归因)` 去重记录，针对 `spoof_failed` 与 `low_power` 给出即时告警。
  - `sd_dump_env` 新增 `shell-zone=<N>` 与 `cool_down` 归因字段（`cause=` / `shell=` / `why=`）。
  - `service.sh` 改用基于单调时钟 `log.up` 的 `sd_log_is_current`，避免 NTP 校时跳变误清当次开机日志，并在启动清理 `run/shell.state`。
- **保留 Fork 特性**：无弹窗静默安装、精简 WebUI/README、`hot_cutoff` 高温保护（`42–55℃`）、未插电 `vusb` 噪声防放大与双电芯功率折算、`state.conf`（`dyn`→`static`）平滑兼容。

## 发布产物

- `QuickCharge-v3.1.18.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
