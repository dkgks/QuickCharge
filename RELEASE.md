# Quick Charge v3.1.23 (Shell)

合入上游 `XiaohaoQvQ/QuickCharge` `v3.2.8` / `v3.2.9` 关键改进并对 UFCS/PPS 自动提流引擎进行全面稳定性与安全加固，继续保留方案 A（默认开启 `ufcs_auto=1` + WebUI 一键开关）、单文件 `lib/qc.sh` 与全套 Fork 特性（`versionCode: 3012301`）。

## 主要变更

- **UFCS / PPS 节点定位与单位锁定加固**：
  - **节点白名单与危险节点排除**：`sd_uf_locate()` 保留精确路径优先，模糊匹配仅允许同时命中协议名（`ufcs`/`pps`）与电流关键字（`curr`/`ibat`/`icl`/`fcc`）的目录，显式排除 `disable`/`vol`/`vbus`/`exit`/`temp`（如 `UFCS_DISABLE`）。
  - **µA/mA 单位锁定与三段式租约**：`ufcs.lease` 升级为 `<proto> <orig> <unit>`；读取 `0` 等低值时保持已锁定单位不再误将 `ua` 退回 `ma`，回滚与恢复严格按原单位写回，且仅在 `force_active` 存在时才执行写 `0`。
  - **安全接管与软退避（`run/ufcs.soft`）**：移除 `1200mA` 猜测兜底；接管前强制电池电压与真实温度可读（读不到温度按安全侧 fail-closed 退出/交还）；若 `force_val` 不可读或超出 `[800, 12000]mA` 区间，仅写入 120 秒软退避 `run/ufcs.soft`（拔线或 `action.sh ufcs on` 立即清除），不再误触发永久 `ufcs.hold`。
  - **回读校验与重启时间回绕修复**：写入 `force_val` 后强制校验回读值落入 `[90%, 110%]` 区间，失败自动按原单位回滚并转入 `ufcs.hold` + 冷却；修复 `sd_uf_cool_ok()` / `sd_uf_soft_ok()` 在设备重启后 `now < t` 导致冷却/退避卡死的问题，启动自检时自动清理残留标记。
- **接管期闭环控制与协议防误判**：
  - **2S 折半下界与租约协议一致性**：2S 串联电池电压折半下界调整为 `5200–10000mV`（支持低电量双电芯）；租约期间检测协议变更（含 `ufcs <-> pps` 切换）立即安全交还。
  - **3 拍防抖与恒流区护航**：`force_active` 掉线改为连续 3 拍防抖（前 2 拍仅重拉 `force_active=1`，连续 3 拍被系统收回才交还并冷却）；恒流区（`mv < target - 80`）仅在控制步长不变且节点值被系统压低时补写（最多 3 次，防内核硬限幅下空转重写）。
  - **安全 votable 协议兜底**：在 MMS / `tech` / `voocchg_ing`（同步多路径）与显式协议字符串之后，仅在 `val > 0` 或（非自持租约且 `force_active=1 && force_val > 0`）时通过 votable 识别 `ufcs`/`pps`，杜绝 PD/VOOC 下残留 `force_val` 误判。
- **调度、CLI 与 WebUI 优化**：
  - `service.sh` 消除 `_sd_pause` 边界重复 tick，持租期间同步将主休眠上限收敛至 `10s`，启动清理一并移除旧 `ufcs.cool` / `ufcs.soft`。
  - `action.sh json` 新增 `uf_hold` / `uf_soft` / `uf_cool` 状态位，CLI 与 WebUI 清晰区分 `节点不可写`、`冷却中`、`退避重试` 与 `已停用`。
- **测试覆盖**：扩展 `tests/ufcs-unit.sh`，覆盖三段租约、`force_val=0` 软退避、重启时间回绕、µA 零值防覆盖与恒流护航、`UFCS_DISABLE` 排除、3 拍防抖、`ufcs <-> pps` 切换交还、2S `5500mV` 折半、读温失败安全交还及安全 votable 协议判定。

## 发布产物

- `QuickCharge-v3.1.23.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
