# Quick Charge v4.0.4 (Shell)

合入上游 `v3.2.88`–`v3.2.89` 的后端稳定性修复，完善高刷刷新率锁定校验与冷却退避机制、活跃刷新率检测与开机早期日志快照计时，同时保留 ColorOS 17 光场液态玻璃 WebUI 与全套安全防护（`versionCode: 4000401`）。

## 主要变更

- **刷新率锁定与守护增强**：
  - `sd_hz_readpair()` 改为纯内存解析并去除临时文件落盘，新增 `_sd_hz_matches()` 同时校验 `peak_refresh_rate` 与 `min_refresh_rate`（兼容 `119.99` 浮点四舍五入），`sd_hz_lowpower()` 在读取异常时安全回退保护；
  - `sd_hz_guard()` 失败 3 次后进入 60 秒退避冷却并同步核验内容帧率策略，亮屏期间每 4 秒补充快速巡检；
  - `sd_hz_now()` 修复 `dumpsys display` 误抓取支持列表第一个 `fps` 的问题，先裁掉 `supportedModes` 再读取当前活跃 `refreshRate`。
- **日志与快照计时优化**：
  - 修复开机早期 `_sd_chg_scan=0` 时快充日志快照可能被误节流的问题，待机态补充每 30 分钟定时心跳，并修复 `-0.0W` 负零显示；
  - `sd_dump_env()` 在关闭日志时提前返回；降低 `USR1` 重载提示级别并移除 `static` 模式每 60 轮的重复摘要日志。
- **测试覆盖**：`tests/cool-unit.sh` 新增 `[25]` 组回归断言验证高刷浮点匹配、`dumpsys` 活跃刷新率解析、守护退避冷却与开机早期快照不误跳过。

## 发布产物

- `QuickCharge-v4.0.4.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
