# Quick Charge (Shell)

适用于 OPPO / 一加 / realme（ColorOS / RealmeUI）的温控伪装与快充解锁模块，支持 **Magisk / KernelSU / APatch**。

> 本仓库 Fork 自 [XiaohaoQvQ/QuickCharge](https://github.com/XiaohaoQvQ/QuickCharge)，并针对稳定性、高温兜底与 CI 构建做了增强。若追求更低资源占用，可选用原生 C 守护进程版：[dkgks/QuickCharge-C](https://github.com/dkgks/QuickCharge-C)。

## 核心特性

- **壳温伪装与三路回读验证**：支持 `charge`（默认，基准 `30℃`，可调 `20–33℃`）、`static`、`off` 三种模式；自动探测 `/proc/shell-temp` 格式（`idx` / `name` / `plain`），写入后回读壳温三路传感器确认生效，并保持 `cool_down` 严格只读（含 `odd` 节点反相归因，不误报温控也不主动写节点）。
- **电压红线 OVP 与亮屏快充联动保护（Fork 双仓同步）**：2 秒切片实时监控单芯电压（双电芯 `≥6000mV` 自动按芯数折算），软线 `ovp_mv`（默认 `4575mV`）连两拍或硬线 `4610mV` 单拍触发时立即撤回 UFCS/PPS 电流票并释放亮屏快充 FCC 覆写，写 `run/ovp.hold` 锁存至拔线（锁存期禁止重夺与重写 FCC；支持 `action.sh ovp <on|off|4300-4650>`）。
- **有界 UFCS / PPS 提流安全熔断（Fork 定制）**：支持 UFCS / PPS 自动提流（含 `charge_technology` 14=SVOOC / 15=UFCS / ≥16=PD 精准识别），默认熔断温度 `42℃`，WebUI 提供 `36–55℃` 有界安全滑块，严格拒绝 `0`（无温度墙）配置。
- **电池伪装真值高温熔断与失读保护（Fork 强化）**：新增有界电池伪装熔断阈值 `batt_stop`（手动模式默认 `44℃`，可调 `36–50℃`）与 `batt_stop_chg`（充电自动伪装默认 `40℃`，可调 `36–50℃`），均带 `3℃` 滞回恢复并严禁设为 `0`（无上限）；真实电池温度无法读取时立即主动撤回伪装（fail-closed），且支持 `uevent` 的 `POWER_SUPPLY_TEMP=` 与 `TEMP=` 双字段解析。
- **物理高温断开兜底（Fork 新增）**：可选 `hot_cutoff`（`off` 或 `42–55℃`），达到阈值后主动恢复真实温控，降温 `3℃` 滞回后自动重接。
- **快充路径解锁与核温伪装**：支持开启核温（`core` / `noncore` `20–100℃`）、电池温度伪装（`batt` `20–45℃`，支持 `batt stop` / `batt stop_chg` 调整熔断阈值）及快充电流限制解除（`unlock`，充电门控 + 写后回读校验 + 20s 功率观测）。
- **高刷刷新率锁定**：支持全局锁定 `90–185Hz`（`soft` / `hard` 模式）与后台掉刷守护（`hzguard`）。
- **全新 ColorOS 17 光场液态玻璃 WebUI（浅色 / 深色 / 跟随系统）**：单文件零外部依赖重构为「监控 / 保护 / 设置」三标签悬浮液态玻璃面板，内置顶部流体云实时状态胶囊、实时快充协议识别（OPPO 私有 UFCS / SuperVOOC / UFCS / PPS / PD 等）、发光双曲线实时功率与电池温度 SVG 曲线（温度缺读自动断线不假补 `0`、`1s / 3s / 5s` 刷新频率持久化、`sampleEpoch` 防过期回调、后台自动暂停）、机身温控直调卡、四重安全保护独立滑块、芯片温控折叠抽屉以及内置运行日志/环境自检查看器；保留单飞 `load()`、`_laneQueue` FIFO 回调队列、30ms 让帧与写失败 300ms 自动回纠。
- **状态原子写入、热点去 fork 与守护保活**：`state.conf` 升级为单趟原子写入并兼容无尾随换行/CRLF；功耗中值计算、刷新率查询与 `action.sh` 热点路径大幅减少子进程 fork；守护启动自动设置 `oom_score_adj=-1000` 并脱离 WebUI cgroup 子组；卸载清理增加路径限定的进程兜底回收。

## 快速上手

1. 前往 [Releases](https://github.com/dkgks/QuickCharge/releases/latest) 下载 `QuickCharge-v4.0.5.zip`。
2. 在 Magisk / KernelSU / APatch 中刷入模块并重启。
3. 通过模块 **WebUI** 或终端执行控制脚本即可调整参数。

### 默认配置

| 配置项 | 默认值 | 可调范围 / 说明 |
| --- | --- | --- |
| 壳温模式 (`temp_mode`) | `charge` | `off` / `static` / `charge` |
| 基准壳温 (`shell_temp`) | `30℃` | `20–33℃`（外加动态曲线偏移 `+12℃`） |
| 物理高温断开 (`hot_cutoff`) | `off` | `off` / `42–55℃`（降温 `3℃` 自动恢复） |
| 电池/核温伪装 | `off` | 电池 `20–45℃`，核心/非核心 `20–100℃` |
| 电池伪装熔断 (`batt_stop`/`batt_stop_chg`) | `44℃` / `40℃` | 真实电池温度有界熔断（`36–50℃`，降温 `3℃` 恢复，失读立即撤回，严禁设 `0`） |
| 电压红线 (`ovp_guard`/`ovp_mv`) | `1` / `4575` | 单芯过压撤票并释放亮屏 FCC 交还原厂（软线 `4300–4650mV` 连两拍 / 硬线 `4610mV` 单拍） |
| UFCS 提流熔断 (`ufcs_auto`/`ufcs_t`) | `1` / `42℃` | 自动接管 UFCS/PPS，WebUI 滑块有界 `36–55℃`（严禁设 `0`） |
| 快充解锁 (`chg_unlock`) | `0`（关） | `on` / `off` |
| 诊断日志 (`log_level`) | `2`（开） | `on`（默认开启详细级）/ `off`（仅留错误） |
| 轮询周期 (`tick`) | `15s` | 守护进程刷新间隔 |

## 常用 CLI 命令

可在 root 终端调用模块目录下的 `action.sh`：

```sh
# 温控模式与温度设置
sh action.sh temp charge          # 启用充电动态温控（可选传入目标温度）
sh action.sh base 29              # 设置基准壳温 (20-33)
sh action.sh cutoff 48            # 设置物理高温断开阈值 (42-55 或 off)
sh action.sh batt 32              # 设置电池伪装温度 (20-45 或 off)
sh action.sh batt stop 44         # 设置手动电池伪装熔断温度 (36-50，严禁设 0)
sh action.sh batt stop_chg 40     # 设置充电自动电池伪装熔断温度 (36-50，严禁设 0)
sh action.sh core 55              # 设置核心温控伪装 (20-100 或 off)
sh action.sh noncore 55           # 设置非核心温控伪装 (20-100 或 off)
sh action.sh unlock on            # 开启快充电流解锁 (on / off)
sh action.sh ufcs on              # UFCS/PPS 自动提流 (on / off / mv N / t N)
sh action.sh ovp on               # 电压红线开关/阈值 (on / off / 4300-4650)

# 刷新率与显示策略
sh action.sh hz 120 soft          # 锁定刷新率 (90-185 [soft|hard] 或 off)
sh action.sh hzguard on           # 刷新率守护开关 (on / off)
sh action.sh overrides on         # 覆盖层开关 (on / off)

# 状态排查与维护
sh action.sh status               # 查看运行状态与当前伪装参数
sh action.sh chg                  # 查看充电器与电池实时状态
sh action.sh tiers                # 查看温控档位与限流点诊断
sh action.sh zones                # 查看已识别的 thermal_zone
sh action.sh logs daemon 50       # 查看日志 (i|w|e|boot|daemon)
sh action.sh level on             # 诊断日志开关 (on / off，默认开启；off 仅留错误)
sh action.sh rebuild              # 重建温控节点映射
sh action.sh restart              # 重启守护进程
sh action.sh reset                # 重置全部配置为默认值
```

## 分支与构建

- 本分支包含基于 GitHub Actions 的单元测试（`chg-unit`、`cool-unit`、`ovp-unit`、`mount-unit`、`zone-rank`、`ufcs-unit`、`tiers-log-unit`）与自动打包 Release 流程。
- 上游致谢：[XiaohaoQvQ/QuickCharge](https://github.com/XiaohaoQvQ/QuickCharge)
