# Quick Charge v3.1.24 (Shell)

合入上游 `XiaohaoQvQ/QuickCharge` `v3.2.10` (`e9f2dd28`)、`v3.2.11` (`e3c045e0`) 与 `141b0336` 全部功能改进，并修复审计发现的多项日志默认/升级陷阱与 `tiers` 诊断单位/判定缺陷，继续保留单文件 `lib/qc.sh` 与全套 Fork 特性（`versionCode: 3012401`）。

## 主要变更

- **诊断日志两态化与默认开启（合入 `e9f2dd28` + 修复 L1/L2/L4）**：
  - **默认值与两态开关**：默认 `log_level` 由 `1` 调整为 `2`（开启即详细级）；CLI（`action.sh level on|off`）、交互菜单与 WebUI 统一收口为两态开关（`开启` / `关闭`，兼容旧参数 `0|1|2|3|4`），同时修正 `action.sh` 帮助文案准确说明 `off` 仅保留错误日志并清理死代码分支。
  - **修复新装与升级卡死（L1/L2）**：同步更新 `customize.sh` 新装默认 `log_level=2`，新增 `defrev < 7` 迁移逻辑将旧配置的 `1`/`3`/`4` 自动归并到 `2`（保留用户主动设置的 `0`）；`sd_state_load` / `sd_state_get` / `sd_state_set` 统一归一化非零值为 `2`，根治旧版 `log_level=3/4` 升级后后台持续刷调试日志且 WebUI 无法关闭的问题。
- **`tiers` 温控档位与限流点诊断重构（合入 `e3c045e0` + `141b0336` + 修复 T1–T7）**：
  - **窄屏双行布局与双路径无遮蔽探测（T4/T5）**：采用更紧凑的双行表格布局并标注 `[oplus]` 来源；同时展示 `$SD_PS/battery` 与 `$SD_OPLUS_CHG` 双方节点，修复 `power_supply` 桩节点遮蔽 `oplus_chg` 真实限流（如 `thermal_charging=1`）的问题；补充探测 `chg_current_max`、`$SD_OPLUS_USB/current_max` 以及 `oplus_cool_down` / `charger/cool_down`；更新 `sd_probe` votable 说明文案。
  - **精确 mA / µA 单位识别与 `charge_control_limit` 档位区分（T1/T2）**：按节点类型与量级（`>100000` 为 µA，否则为 mA）转换电流，修复 `bcc_current` / `oplus_chg/*` / `input_current_limit` 被误除 `1000` 导致少显示 1000 倍以及 `<1000mA` 丢单位、遗漏 `chg_current_max` 的问题；`charge_control_limit` 自动区分温控档位索引（如 `档位 4`，不再误报 `0mA`）与电流值。
  - **安全限流点判定与离线保护（T3/T5/T6/T7）**：独立校验归一化 mA 后的 `fcc` 与 `cmax`（支持 `chg_current_max` 兜底且限幅 `<=50000mA`），修复单侧为空时 `[ "" -gt 0 ]` 语法报错、跨路径混用 mA/µA 误判及 32 位整数溢出；区分 `cool_down=1`（10W 用户限流）与 `>=2`（温控降档）；`thermal_charging` 判定支持所有非零值；未插电离线状态跳过无效限流判定并先执行 `sd_proto_forget` 防协议缓存陈旧；全面修复 `dash`/`mksh`/BusyBox 引号分词及前导零（如 `0800`）八进制解析风险。
- **测试覆盖**：新增 `tests/tiers-log-unit.sh` 并接入 GitHub Actions CI，完整覆盖 `log_level` 默认/归一化/迁移与 `sd_tier_report` 全矩阵场景（T1–T7）。

## 发布产物

- `QuickCharge-v3.1.24.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
