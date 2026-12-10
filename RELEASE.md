# Quick Charge v3.1.30 (Shell)

同步上游 `XiaohaoQvQ/QuickCharge` `v3.2.42` 帧率表适配修复，并修复真实设备环境下日志中覆盖层挂载计数显示偏少的问题，同时维持对 100W 私有协议与原厂电压/电量保护阶梯的严格尊重（`versionCode: 3013001`）。

## 主要变更

- **温度-帧率表改写按设备原厂最高档自适应（源自 `v3.2.42`）**：
  - `sd_xf_fps` 不再将 `thermallevel_to_fps.xml` 中的所有 `fps` 硬改写为 `144`，而是先扫描文件内的最高数值（如 120Hz 机型为 `120`、144Hz 为 `144`、165Hz 为 `165`）再统一替换，避免 120Hz 屏幕因 `144` 越界被系统回落到 90Hz，也不会反向限制 165Hz 机型。
  - 若配置文件中无 `fps` 属性，原样复制并视为无差异，不误报改写失败。
- **环境日志 `mounts=` 挂载条数统计修复**：
  - `sd_dump_env` 统计 `/proc/self/mountinfo` 第 4 列时同步匹配去除 `/data` 前缀的路径（`/adb/...`），解决真机覆盖层全部生效但日志误显示 `mounts=0` 的统计问题。
- **测试覆盖**：`tests/cool-unit.sh` 新增第 `[20]` 组回归断言（`120/90.5/60 -> 120`、`165 -> 165`、无 `fps` 属性原样复制及 `sd_dump_env` 去 `/data` 前缀统计）。

## 发布产物

- `QuickCharge-v3.1.30.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
