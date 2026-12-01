# Quick Charge v3.1.22 (Shell)

合入上游 `XiaohaoQvQ/QuickCharge` 重写版 `v3.2.6`（`lib/feat/ufcs.sh` 公有快充自动提流引擎 + MMS 优先协议识别 + 2 秒切片闭环）与 `v3.2.7`（GPLv3 协议合规清理），采用方案 A（默认开启并保留 WebUI 开关与 2S 双电芯/回读回滚增强），保持单文件 `lib/qc.sh` 与本分支全套特性（`versionCode: 3012201`）。

## 主要变更

- **全新 `ufcs` 自动提流引擎（默认开启，方案 A 保留 WebUI 开关）**：
  - **MMS 在线位优先识别**：`sd_proto_resolve()` 优先扫描 `/sys/class/oplus_mms/{ufcs,pps,vooc,pd}` 的 `item_id=0 && data=1`，仅单协议在线时采信（多协议同时在线判 `unknown` 防止误写），全离线回退旧逻辑，并在守护/JSON 采样时执行 `sd_proto_forget` 每拍清缓存。
  - **硬件与单位兼容性大幅提升**：`sd_uf_locate()` 支持模糊扫描 `/proc/oplus-votable` 节点目录；`sd_uf_read()` / `sd_uf_put()` 自动识别 `µA`（`>20000`）与 `mA` 并按原单位写回；接管沿用当前票值（下限 `1200mA`）而非跌回固定初值。
  - **2 秒切片比例控制**：主循环 `_sd_pause` 按 2 秒切片运行 `sd_uf_tick`，其余温控仍保持 `tick=15s`；死区 `±80mV`，步长 `(target - mv) / 2` 限幅 `[-800, +400]`、总量程 `1000–6000mA`；接管期间 `sd_scr_tick` 自动让位；CLI 更新为 `sh action.sh ufcs on|off|mv <4000-4600>|t <36-60>`（熔断温度默认 `42℃`，冷却 5 分钟）。
  - **方案 A 交互与安全增强**：WebUI「核心参数」卡片展示实时提流状态（`XmA` / `待接管` / `已停用` / `不适用`）并提供一键开关；保留 2S 双电芯电压折半（`6000–10000mV -> ÷2`）、`force_val`/`force_active` 写入回读校验与失败自动回滚、以及 `hot_cutoff` 联动交还。
- **GPLv3 许可合规清理（同步 `v3.2.7`）**：
  - 移除各脚本、WebUI 页脚、`module.prop` 与 `src/qcmon.c` 中的非 GPLv3 附加限制声明，统一回归纯 GPLv3 开源规范。
- **测试覆盖**：新增 [tests/ufcs-unit.sh](tests/ufcs-unit.sh)（替代旧 `vote-unit.sh`），覆盖 MMS 单/多线识别、缓存失效、比例控制律、µA 单位、2S 折半、模糊节点扫描、回读回滚、亮屏让位与 WebUI/CLI 接线断言并接入 CI。

## 发布产物

- `QuickCharge-v3.1.22.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
