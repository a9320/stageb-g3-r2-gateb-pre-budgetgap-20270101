# 事实摘要 · G3 新 run `g3-r2-20261231` · 预算监控断采（宿主重启）· 2027-01-01

## 时间线（只读采集）
| 时间（+08:00） | 事件 |
|---|---|
| 2026-12-31 22:07:37.891680 | Gate 0 ① 新 EV `ic27-tmp/g3-r2-20261231/08-budget/` 创建；② 预算监控启动（PID 18552 / FILETIME 134431996576110310）；首样本 `sample_index=0` |
| 2026-12-31 22:2x–22:5x | Gate A：核验同一实例仍在运行（pid 18552，age 0.77s ≤10s；未启动第二实例）；V0–V8 执行（见 `GPT建议120` / Gate A 回执） |
| 2026-12-31 23:21:09.344735 | **最后样本**：idx 875，pid 18552，status OK，total_allocation_bytes 3,362,977,608，files_count 12；`budget_state.json` 同步为该 ts |
| （此后） | 无新样本 —— 监控进程终止（宿主关机/重启） |
| 2027-01-01 11:57:37 | Windows `LastBootUpTime`（宿主重启完成） |
| 2027-01-01 12:21 | 只读复查：`Get-Process -Id 18552` = NOT_FOUND；`Win32_Process` 无 cmdline 含 `g1e_budget_monitor` 的 python 进程；`wsl -l -v` 三发行版均 Stopped；`budget_samples.jsonl` / `budget_state.json` 最后 ts 仍为 `2026-12-31T23:21:09.344735+08:00` |

## 数字
- `budget_samples.jsonl`：876 行；sample_index 0–875；pids={18552}；首 `2026-12-31T22:07:37.891680+08:00`；末 `2026-12-31T23:21:09.344735+08:00`；size 359,050 B；sha256 `72675e026cbbdc8cea91bef5d2b1821293170e1e796919d08ad166f4f8818481`
- `budget_state.json`：197 B；`{"ts":"2026-12-31T23:21:09.344735+08:00","pid":18552,"proc_start_utc_filetime":134431996576110310,"sample_index":875,"status":"OK","total_allocation_bytes":3362977608,"files_count":12}`
- 断采时长：自 2026-12-31 23:21:09 → 2027-01-01 12:21 ≈ 13.0 h（包含关机时段；重启后 11:57:37 起至采集时亦未重起监控）
- 预算额度：hard_cap 20,000,000,000 B；最后观测 3,362,977,608 B（约 16.8%，未触及 warning 18,000,000,000）

## WSL 状态（`wsl -l -v`）
```
  NAME                      STATE           VERSION
* Ubuntu-24.04              Stopped         2
  docker-desktop            Stopped         2
  bench-pilot-disposable    Stopped         2
```
→ 重启导致 WSL 停止；keepalive（此前 pid 395 sleep 14400，到期后已消失）不复存在。恢复时须按任务书 §2.2：核 SHA → apply isolation → 六项复验。

## 未做（严格只读）
- 未重起预算监控；未写任何 `08-budget/` 文件；未启动 WSL/docker；未执行任何 Gate B 步骤；未改冻结件。
