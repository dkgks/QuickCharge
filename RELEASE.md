# Quick Charge v3.1.32 (Shell)

修复真机运行期遇到的异常 sysfs 节点触发 `tr` 满核卡死问题，同步修复同次开机重跑启动脚本清空日志、软链配置目录重复生成及满电快照标签显示问题（`versionCode: 3013201`）。

## 主要变更

- **根治 `sd_read1` 读取异常 sysfs 节点导致 `tr` 满核死循环**：
  - sysfs 节点 `stat` 大小恒为 4096（`[ -s ]` 为真），部分节点（如部分机型的 `normal_current_now`）在 `read()` 报错时若退回到 `tr -d ' \t\r\n' <"$1"`，会导致 Android `tr` 进程陷入死循环占满单核 CPU 并卡住 `service.sh`。
  - `sd_read1` 改用纯 shell 有界 `while IFS= read -r` 读取并移除 `tr -d` 兜底，兼容无尾随换行、首行空白及错误节点读取失败返回。
- **同次开机重跑 `post-fs-data.sh` 保留已有日志**：
  - `post-fs-data.sh` 在调用 `sd_log_reset` 前增加 `sd_log_is_current` 检查，仅在冷重启（`boot_id` 变化）或首次建立日志时重置 `log.txt` / `log.old.txt`，同次开机内的热重载或软重启不再误清前半程充电日志。
- **配置扫描软链目录去重**：
  - `sd_build_overrides` 遍历 `SD_CFG_DIRS` 时先通过 `pwd -P` 解析物理路径去重，避免 `/system/vendor/etc` 与 `/vendor/etc` 为同一软链目录时生成重复覆盖文件并误报「部分挂载」。
- **满电状态日志标签修正**：
  - `sd_chg_snapshot` 在电池状态切换为 `Full` 时使用「充满」标签，不再误显示为「插电」。
- **测试覆盖**：`tests/cool-unit.sh` 新增第 `[21]` 组回归断言。

## 发布产物

- `QuickCharge-v3.1.32.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
