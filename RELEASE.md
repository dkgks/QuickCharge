# Quick Charge v3.1.25 (Shell)

基于实机抓包诊断修复 ColorOS 17 / SM8850（如 realme RMX5200 等机型）`/proc/shell-temp` 读写格式不对称导致亮屏 SuperVOOC 仅约 10W 的问题，同时保留全套 Fork 特性与三路闭环校验（`versionCode: 3012501`）。

## 主要变更

- **修复 `/proc/shell-temp` 单值读出却需 `idx` 写入导致的亮屏降档（实机根因修复）**：
  - **写后即验与自动回退（`plain -> idx -> name`）**：部分 Oplus 内核读取 `/proc/shell-temp` 返回无换行的单整数（如 `39329`），旧版 `sd_shell_fmt_detect` 会误判并缓存为 `plain` 格式（仅写 `25000\n`），而被内核静默忽略、只接受 `<index> <millideg>`（`0 25000\n`..`9 25000\n`）。现每次写入 `/proc/shell-temp` 后立即通过 `sd_shell_proc_temp` 回读校验，若写入被拒或回读仍偏离目标 `>2℃`，自动轮询回退到 `idx` / `name` / `plain` 并刷新缓存 `run/shell.fmt`（同时记录切换日志）。
  - **单值 `idx` 写入容错与无换行读取**：`sd_shell_proc_write_fmt` 在部分通道（如 `4..9`）返回 `EINVAL` 时不再提前中断，只要任一索引写入成功即继续；`sd_shell_proc_temp` 使用 `while IFS= read -r line || [ -n "$line" ]` 兼容无末尾换行符节点及多行 `idx` / `name` 输出。
- **壳温闭环校验纳管 `/proc/shell-temp` 与开机清理陈旧格式缓存**：
  - `sd_shell_verify()` 现同步校验三路 `thermal_zone` 与 `/proc/shell-temp` 回读温度，防止 `emul_temp` 生效但 `/proc/shell-temp` 保持真实高温时误判 `ok=1` 并卡死在缓存快路径。
  - `post-fs-data.sh` 与 `service.sh` 启动清理阶段一并移除旧 `run/shell.fmt`，避免跨版本升级残留错误格式缓存。
- **测试覆盖**：`tests/cool-unit.sh` 新增 `[6b]` 组测试，覆盖无换行 `/proc/shell-temp` 读取、回读漂移判失败与 `plain -> idx` 自动切换写入。

## 发布产物

- `QuickCharge-v3.1.25.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
