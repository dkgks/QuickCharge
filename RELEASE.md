# Quick Charge v3.1.19 (Shell)

整合上游 `v3.2.2` / `v3.2.3` 关键稳定性修复、ColorOS 节点兼容与 `charge` 模式电池温区保护，保留单文件 `lib/qc.sh`、旧版 `state.conf` 兼容性及本分支全部优化（`versionCode: 3011901`）。

## 主要变更

- **ColorOS 亮屏快充节点扩展与自动容错**：
  - FCC 候选表新增 `bcc_current`、`bcc_max`、`normal_current_now`、`charge_control_limit`（基础候选共 17 个）；写入失败或回读低于目标 80% 时自动记入 `run/scr.bad` 并顺延至下一候选（拔线清空），同时支持亮屏实快充（`≥2.5A`）阶段自动记录基准。
- **`charge` 模式自动电池温区伪装**：
  - 仅在充电中且未单独设置 `batt_spoof` 时，自动按 `min(shell_temp, 34)℃` 伪装电池热区并在拔线时撤销；若物理电池温度达到 `42℃` 则自动撤回（降温至 `≤39℃` 滞回恢复），避免误限流同时守住电芯安全底线。
  - `cool_down` 日志新增 `batt=<real>/<spoof>` 字段，归因为 `thermal` 时给出电池温区/阶段策略提示。
- **`oplus_chg/usb` 链路与 `boot_id` 判定修复**：
  - `sd_dump_env`、`sd_chg_input_v` 与 `sd_chg_line_fill` 优先读取 `$SD_OPLUS_USB`（`type` / `real_type` / `current_now` / `voltage_now` / `voocchg_ing`），并在 `|ibat| ≥ 8A` 而 `voocchg_ing=0` 时显示 `vooc=?`。
  - `qc_phase`、`qc_phase_fresh` 与 `sd_boot_mark` / `sd_boot_seen` 结合内核 `/proc/sys/kernel/random/boot_id` 区分不同开机周期；优化 NoMount `nm add/del` 元数据重注、空产物保护及启动竞态窗口（60×0.15s + 8s 存活复检）。
- **保留 Fork 特性**：无弹窗静默安装、精简 WebUI/README、`hot_cutoff` 高温保护（`42–55℃`）、未插电 `vusb` 噪声防放大与双电芯功率折算、`state.conf`（`dyn`→`static`）平滑兼容。

## 发布产物

- `QuickCharge-v3.1.19.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
