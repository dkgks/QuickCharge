# Quick Charge v3.1.25 (Shell)

基于实机抓包诊断同时修复两项影响 ColorOS 17 / SM8850 / KernelSU 用户体验的隐藏问题：（1）`/proc/shell-temp` 读写格式不对称导致亮屏 SuperVOOC 仅约 10W；（2）Android Toybox `tr -d '\000'` 误判健康 UTF-8 `module.prop` 触发 UTF-16 误转码，导致 KernelSU 不显示模块名称、版本号与作者（`versionCode: 3012501`）。

## 主要变更

- **修复 `/proc/shell-temp` 单值读出却需 `idx` 写入导致的亮屏降档（实机根因修复）**：
  - **写后即验与自动回退（`plain -> idx -> name`）**：部分 Oplus 内核读取 `/proc/shell-temp` 返回无换行的单整数（如 `39329`），旧版 `sd_shell_fmt_detect` 会误判并缓存为 `plain` 格式（仅写 `25000\n`），而被内核静默忽略、只接受 `<index> <millideg>`（`0 25000\n`..`9 25000\n`）。现每次写入 `/proc/shell-temp` 后立即通过 `sd_shell_proc_temp` 回读校验，若写入被拒或回读仍偏离目标 `>2℃`，自动轮询回退到 `idx` / `name` / `plain` 并刷新缓存 `run/shell.fmt`（同时记录切换日志）。
  - **单值 `idx` 写入容错与无换行读取**：`sd_shell_proc_write_fmt` 在部分通道（如 `4..9`）返回 `EINVAL` 时不再提前中断，只要任一索引写入成功即继续；`sd_shell_proc_temp` 使用 `while IFS= read -r line || [ -n "$line" ]` 兼容无末尾换行符节点及多行 `idx` / `name` 输出。
- **壳温闭环校验纳管 `/proc/shell-temp` 与开机清理陈旧格式缓存**：
  - `sd_shell_verify()` 现同步校验三路 `thermal_zone` 与 `/proc/shell-temp` 回读温度，防止 `emul_temp` 生效但 `/proc/shell-temp` 保持真实高温时误判 `ok=1` 并卡死在缓存快路径。
  - `post-fs-data.sh` 与 `service.sh` 启动清理阶段一并移除旧 `run/shell.fmt`，避免跨版本升级残留错误格式缓存。
- **修复 KernelSU 中模块名称 / 版本 / 作者消失（Toybox `tr -d '\000'` 误杀 `module.prop`）**：
  - `sd_prop_has_nul()` 改用 `od -tx1` 精确检测真正的 `0x00` 字节，修复 Android Toybox `tr -d '\000'` 将后两位 `00` 当作字面 ASCII `'0'` 删除（删掉 `versionCode=3012400` 里的 `0`）从而把正常 UTF-8 `module.prop` 误判为 UTF-16 并覆写为乱码（`摩婴極正...`）的严重缺陷。
  - 加固 `sd_prop_fix()` 与 `sd_sync_desc()`：转码输出必须包含 `id=`、`^name=`、`^version=` 方可替换原文件，写入前固定权限 `0644`，拒绝覆写缺失关键字段的文件。
- **测试覆盖**：`tests/cool-unit.sh` 新增 `[6b]`（无换行 `/proc/shell-temp` 读取与 `plain -> idx` 自动切换）与 `[13]`（`module.prop` NUL 误判防护、UTF-16 恢复与 `sd_sync_desc` 完整性校验）。

## 发布产物

- `QuickCharge-v3.1.25.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
