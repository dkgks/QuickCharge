# Quick Charge v3.1.29 (Shell)

同步上游 `XiaohaoQvQ/QuickCharge` `v3.2.27`–`v3.2.40` 中的 9 项安全/可靠性修复与 WebUI 响应重构，并新增有界 UFCS 提流熔断温度滑块（`36–55℃`，默认 `42℃`），继续坚持 `cool_down` 严格只读与 Fork 全部安全底线（`versionCode: 3012901`）。

## 主要变更

- **OVP 红线联动释放亮屏快充 FCC（源自 `v3.2.35`/`v3.2.37`）**：
  - `_sd_ovp_fire` 触发时除撤回 UFCS/PPS 票外，同步调用 `sd_scr_release` 还原亮屏快充 FCC，并修复写 `run/ovp.hold` 使用有效单调开机时间 `qc_up`（避免空时间戳）。
  - `sd_scr_tick` 入口检查 `run/ovp.hold`，红线锁存期间不再继续覆写 FCC。
- **快充协议 `charge_technology` 精准映射（源自 `v3.2.40`）**：
  - `sd_proto_resolve` 细分 `14 -> vooc`（SVOOC，修复 ColorOS 16 / realme UI 7 下 65W SVOOC 误判为 PD）、`15 -> ufcs`、`>=16 -> pd`。
- **KSU / WebUI 守护保活脱离 cgroup（源自 `v3.2.34`）**：
  - `service.sh` 守护启动时尽力设置 `oom_score_adj=-1000` 并退出 WebUI 所在 cgroup v2 子组；`setsid` 改为优先查找绝对路径，减少划掉管理器后台误杀守护的风险。
- **挂载来源归属校验与 `/data` 前缀修复（源自 `v3.2.36`+`v3.2.37`）**：
  - 新增 `_sd_root_pfx` 匹配 `/proc/self/mountinfo` 第 4 列的完整路径及去 `/data` 形态（`/adb/...`），`sd_umount_overrides` 先记录本模块归属再卸载，防止误卸其它模块的 bind mount。
- **跨重启时间基准保护（源自 `v3.2.35`+`v3.2.37`）**：
  - 为 `mw.state`、`ovr.try`、`nm.lock` 补齐 `now < last` 跨开机重置，避免重启后 uptime 归零导致覆盖层补挂/重注入长时间阻塞。
- **电流单位防抖与 FCC 候选顺序优化（源自 `v3.2.36`+`v3.2.37`）**：
  - `_sd_cur_small_charging_ma` 补充持续 3 秒 `Charging` 防抖与拔线/`>30s` 跨段超时重置，避免刚插电瞬间 µA 小读数误锁 mA；将测量型节点 `normal_current_now` 降至 `sd_scr_fcc_node` 末位兜底。
- **阶梯限流解锁安全门控与观测（源自 `v3.2.35`+`v3.2.36`）**：
  - `sd_unlock_tick` 仅在 `Charging|Full` 时写入、写后回读校验并记录 20 秒功率观测日志（32 位安全双电芯功率计算与单调开机时间）。
- **只读诊断与环境采样修复（源自 `v3.2.27`/`v3.2.28`/`v3.2.35`）**：
  - `cool_down` 继续保持**严格只读**；`sd_pwr_cause` 新增 `odd` 归因（壳温正常且 `|ibat| > 2.5A` 时识别反相节点，仅记录不介入）。
  - `sd_dump_env` 哨兵温度改读真实温度 `sd_zone_real_v`；`sd_xf_hightemp` 日志记录翻转的 XML 属性统计。
- **WebUI 响应重构与有界 UFCS 提流安全滑块（源自 `v3.2.32`+`v3.2.33` + Fork 安全定制）**：
  - `load()` 单飞 + `_loadAgain` 补跑标记、`_inflight` 同命令去重、滑块命令返回即解锁（8 秒兜底）+ 900ms 合并刷新、`rebuild` 60 秒 / `restart` 30 秒超时与禁用态、`:disabled` 旋转动画、同步 exec 宿主 30ms 让帧重绘，以及刷新按钮区分「已在刷新中」与真实错误提示。
  - 核心参数区新增**有界 UFCS/PPS 提流熔断温度滑块**（`36–55℃`，默认 `42℃`），**严格保留安全上限且不提供 `0`/无上限选项**；保留 `shQuote()`、`#hotCut`、`#ufAuto` 等全部 Fork 特性。
- **主动排除的上游不安全变更**：
  - 拒绝取消电池温区真值熔断（`v3.2.30`）、拒绝默认开启且无温度上限的 `boost=1`（`v3.2.31`）、拒绝 `ufcs_t=0`（取消温度墙）与默认升至 `46℃`（`v3.2.38`/`v3.2.39`）、拒绝卸载脚本向 `/proc/shell-temp` 写 `0`（避免触发 0℃ 低温保护），以及拒绝安装期 QQ 弹窗与非 GPLv3 限制声明。

## 发布产物

- `QuickCharge-v3.1.29.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
