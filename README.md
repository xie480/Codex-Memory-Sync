# Codex-Memory-Sync

个人 AI 记忆增量持久化 Skill 与 CLI，基于 Python 3.11+ 标准库，无额外依赖。Codex 原生生成式记忆仅在本机按字节增量备份；ChatGPT 和 Dot 由已授权的 Agent 提取结构化摘要，不提供虚假的完整原生记忆导出。不改变三端原有的记忆设置。

## 使用方式

在仓库根目录运行（PowerShell）：

```powershell
python -B -m memory_sync --help
python -B -m memory_sync sync
python -B -m memory_sync sync --package "D:\Codex\Memory-Sync\input.json"
python -B -m memory_sync status
python -B -m memory_sync search --query ComfyUI
python -B -m memory_sync export --project anima --format markdown --output "D:\AIStudio\anima-context.md"
```

默认数据目录 `D:\AIStudio\Memory`，可使用命令行全局参数 `--root` 或环境变量 `MEMORY_SYNC_ROOT` 指定其他目录。原始 Codex 文件在 `raw/codex/` 下保留相对目录；`manifest.json` 保存结构化事实、来源水位及已应用的 batch ID；`raw/codex-manifest.json` 保存文件哈希、缺失/跳过情况。历史目录仅保存脱敏记录的变化。Markdown 视图由结构化事实重建。

## Skill 与云端任务

仓库根目录的 `SKILL.md` 是可用 Skill。可将仓库作为 `memory-sync` Skill 目录安装，或将 Codex 全局 Skill 目录中的 `memory-sync` junction 指向仓库。当前 Windows 项目直接开发，无需额外 Python 包。

[增量包协议](references/package.md) 定义云端生成的 JSON 数据。由 Dot 每天约北京时间 20:00 执行调度，离线仅暂存私有 Library 的脱敏增量，连接后补同步。CLI 不登录第三方服务，也不能自行读取 ChatGPT、Dot 原生记忆。不能保证所有来源覆盖完整；查看 status 判断实际水位。用户内容不进入 Git 代码仓库。

## 精细云端记忆与交接

新 ChatGPT / Dot 增量使用 schema 2；项目和任务必须记录目标、进度、决策、下一步、阻塞以及 PRD、技术文档、工作流、代码仓库、最终产物等资料的定位、版本和验证状态。旧 schema 1 支持重放；精细内容不会被旧摘要静默覆盖。搜索与导出包含详情，status 可显示精细记录与仍待补充的旧项目。

## 版本、修订、恢复

`search/show/load/export` 都支持按 project、category、query 筛选；`correct --record PATH.json` 记录用户确认的修订。`forget RECORD_ID --confirm` 仅排除后续使用，不物理删除历史。恢复先用 `restore HISTORY_ID RECORD_ID --side before` 预览，经确认添加 `--confirm`。只有在 JSON 文件实际存在且校验正确后才应用；原生 Codex 目录始终只读。不同来源冲突时保留版本，显式用户修订优先。

CLI 状态码：0 成功，2 部分失败、输入不合法或确认未提供。检查 raw 状态与每个 package 的结果，不将部分成功当成完整成功。普通文件可能包含敏感背景，建议启用 Windows 磁盘加密及访问控制；凭据扫描是启发式，不保证无遗漏。

## 验证

```powershell
$env:MEMORY_SYNC_TEST_TMP = 'D:\Codex\Memory-Sync-Tests'
New-Item -ItemType Directory -Force -Path $env:MEMORY_SYNC_TEST_TMP | Out-Null
python -B -m unittest discover -s tests -v
```

设计依据：`doc/PRD.md`（v0.2，私有本地技术文档）、`doc/implementation.md`。不自动推送远程仓库。
