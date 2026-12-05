# Quick Charge v3.1.28 (Shell)

采用稳健合入策略（方案 A），同步上游 `XiaohaoQvQ/QuickCharge` `v3.2.24`–`v3.2.26` 中的电压红线 OVP 保护、慢开机容错、关键守护/卸载/WebUI 修复，保持 `cool_down` 只读稳健策略，同时保留 Fork 全套核心特性（`versionCode: 3012801`）。

## 主要变更

- **电池电压红线 OVP 保护（源自 `v3.2.24`，不写 `CHG_DISABLE`）**：
  - `sd_ovp_tick` 接入 2 秒切片与主循环：单芯软线 `ovp_mv`（默认 `4575mV`，可配 `4300–4650mV`）连续两拍或硬线 `4610mV` 单拍触发；`≥6000mV` 双电芯整包自动按芯数折算单芯电压。
  - 触发后立即调用 `sd_uf_release` 撤回 UFCS/PPS 电流票交还原厂控制，并写入 `run/ovp.hold` 锁存至拔线（`sd_uf_tick` 在锁存期直接返回防止重夺；回落 `≤4200mV` 重置计数）；停充完全交由原厂，不干预 `cool_down` 或 `CHG_DISABLE`。
  - 新增 `action.sh ovp <on|off|4300-4650>`、`status` 电压红线状态展示，以及 `action.sh reset` / `uninstall.sh` 对 `ovp.hold` 的清理。
- **慢开机机型守护拉起修复（源自 `v3.2.26`）**：
  - `service.sh` 等待 `sys.boot_completed` 超 60s 不再直接 `exit 0` 放弃启动，改为记录警告并继续启动守护（未就绪时不写 `boot.count=0`，守护内部继续完成等待），解决慢开机机型守护从未运行导致温控彻底失效的问题。
- **守护重扫、卸载与 WebUI 加固（源自 `v3.2.25`）**：
  - `service.sh` 补齐 `_sd_temp_fail` 递增逻辑，连续 2 次读不到温度即触发温区重扫。
  - `uninstall.sh` 读取 `/proc/$pid/cmdline` 补齐 `-a` 参数，避免 NUL 分隔符导致守护进程漏杀。
  - `webroot/index.html`：支持非六档自定义刷新率显示与调整提示、CPU 伪装滑块上限由 `70` 升至 `100`、记忆电池/CPU 关闭前的滑块数值、顶部摘要 `summary()` 改用 `textContent` 纯文本防止 XSS、探测超时放宽至 `3000ms`、以及 `power` 采样失败时在卡片提示。
- **测试覆盖**：新增 `tests/ovp-unit.sh` 单元测试，并扩展 `tests/cool-unit.sh` 第 `[18]` 组与 `tests/c-test.sh` 第 `[33]` 组回归，全部接入 GitHub Actions CI。

## 发布产物

- `QuickCharge-v3.1.28.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
