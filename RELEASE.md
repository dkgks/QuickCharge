# Quick Charge v3.1.21 (Shell)

合入上游 `v3.2.6` UFCS / PPS 协议电流投票接管（`vote`），并补齐双电芯电压折半、`Full` 满电 / `hot_cutoff` 联动撤销及多处健壮性优化，保留单文件 `lib/qc.sh`、旧版 `state.conf` 兼容性及本分支全部特性（`versionCode: 3012101`）。

## 主要变更

- **UFCS / PPS 协议投票接管（默认关闭，需手动开启）**：
  - 写入 `/proc/oplus-votable/{UFCS,PPS}_CURR` 的 `force_val` 与 `force_active=1` 绕开温控低票仲裁（不修改 `cool_down`），按电池电压闭环调节票值（默认目标 `4400mV`，步进 `200mA`，最小间隔 `3s`）。
  - 支持 `on`（仅亮屏）/ `always`（充电全程）/ `off`（立即交还）及 `mv` / `init` / `max` / `step` 调参；WebUI 面板「极限功率」区同步新增快捷按钮与开关提示。
  - 对原装 VOOC / SuperVOOC 私有协议自动跳过并提示，不产生误写入。
- **完备安全护栏与 Fork 增强**：
  - 电池温度 `≥42℃` 自动撤销并进入 5 分钟冷却（`run/vote.cool`）；严格按先 `force_active=0` 再复原 `force_val` 顺序释放。
  - 系统主动收回 `force_active` 或节点不可写时立即放弃并写 `run/vote.hold`；持久化 `vote.lease` 跨重启动恢复/清理。
  - 在上游基础上额外兼容双电芯串联电压读数（`6000–10000mV` 自动折半）、`Full` 满电状态自动交还、并与 `hot_cutoff` 高温保护联动撤销；`sd_proto_resolve` 优先探测 `$SD_OPLUS_USB` 类型节点。
- **测试扩展**：新增 [tests/vote-unit.sh](tests/vote-unit.sh) 覆盖全部 `vote` 逻辑及双电芯 / `Full` 边界用例，并接入 GitHub Actions CI。

## 发布产物

- `QuickCharge-v3.1.21.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
