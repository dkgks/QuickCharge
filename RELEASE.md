# Quick Charge v4.0.1 (Shell)

优化新版 WebUI「电池电压」遥测显示：双电芯机型分别显示两块电芯电压，并修复未充电时 USB 口待机底噪误显示为输入电压的问题（`versionCode: 4000101`）。

## 主要变更

- **双电芯电压分开显示**：
  - `sd_power_json()` 新增 `v1`、`v2` 两节电芯实测电压字段（即使在低电流放电阶段也能从 `bcc_parms` 读取）；WebUI 在双电芯设备上于「电池电压」一栏直接并排显示两块电芯电压（如 `4.22 / 4.21V`），单电芯设备维持单电压显示。
- **输入充电电压仅在充电时显示**：
  - `sd_power_json()` 仅在电池处于 `Charging` 或 `Full` 且有效输入 ≥ `3.5V` 时采集 `vusb`，彻底避免未插电状态下 `usb/voltage_now` 极小底噪（如 `3000µV`）被放大成 `3.00V` 显示在副行中；非充电状态改显示 `放电 xxA` / `待机 xxA`。
- **测试覆盖**：`tests/cool-unit.sh` 新增 `[24]` 组回归断言验证未充电噪声屏蔽与双电芯 `v1`/`v2` 字段输出。

## 发布产物

- `QuickCharge-v4.0.1.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
