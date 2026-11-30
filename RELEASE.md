# Quick Charge v3.1.20 (Shell)

合入上游 `v3.2.4` / `v3.2.5` 覆盖层自愈与 NoMount 安全防护重构，保留单文件 `lib/qc.sh`、旧版 `state.conf` 兼容性及本分支全部优化（`versionCode: 3012001`）。

## 主要变更

- **消除「开机 0 挂载」与空目录残骸误判**：
  - 新增 `sd_ovr_file_count()`，在 `post-fs-data.sh`、`service.sh` 与 `sd_build_overrides()` 中统一按真实文件数判空，避免异常生成遗留空目录时误判为“已是最新”。
  - `service.sh` 移除 `[ -s "$SD_MOUNTS" ]` 前置条件，修复 NoMount 模式下覆盖层为空时不触发重建兜底的问题；`sd_mount_overrides()` 在产物为空时自动触发节流重建（20s `sd_ovr_rebuild_guard`）或通过 `sd_nm_adopt()` 从镜像目录复原 `nm.list`。
- **NoMount 安全防护与守护自动补挂**：
  - `sd_nm_bin()` / `sd_nm_health()` 统一为 `nm ver` 增加 5s 超时健康检查，NoMount 无响应时立即停手，绝不发送 `nm del` 破坏现有规则；`sd_nm_reload()` 增加 `$SD_RUN/nm.lock` 并发锁与 10s 命令超时，且彻底不触发元模块私有 `metamount.sh`。
  - 新增守护侧兜底 `sd_mount_watch()`：按 `60s → 180s → 600s`（最多 3 次）退避补挂，严格尊重 `safe-mode` 与 `overrides_off`；开机 180s 后若 NoMount 仍无响应则写入 `run/mw.hold` 暂停本次开机重试（支持 `SD_MW_UP` 时钟注入测试）。
- **启动并发与诊断增强**：
  - 新增 `run/launch.pid` 与 `sd_launch_alive()`，`sd_daemon_launch()` 等待窗口扩展至 `120 × 0.25s`（30s），避免开机 I/O 繁忙时重复拉起双进程。
  - `sd_dump_env` 改用 `sd_mount_mode()` 并于 `phase=` 行附带 `产物=<N>`，`qc_overrides_state_fill()` 细分 NoMount 三类未就绪原因。
- **保留 Fork 特性**：无弹窗静默安装、精简 WebUI/README、`hot_cutoff` 高温保护（`42–55℃`）、`charge` 模式自动电池温区伪装（42℃ 安全撤回）、未插电 `vusb` 噪声防放大与双电芯功率折算、`state.conf`（`dyn`→`static`）兼容。

## 发布产物

- `QuickCharge-v3.1.20.zip`：Magisk / KernelSU / APatch 可刷入模块包
- `update.json`：模块在线更新元数据
- `RELEASE.md`：本版本更新说明
