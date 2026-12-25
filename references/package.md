# 增量包协议（schema 1）

每个 JSON 文件只包含一个来源：`dot`、`chatgpt`、`codex`。明确来源和实际覆盖范围。一次采集一个稳定的 `batch_id`，只加入新增或实际变化的记录；重复导入同一包不会产生新历史。禁止将不存在的领域伪装成已完整采集。

```json
{
  "schema": 1,
  "source": "dot",
  "batch_id": "synthetic-20261225-001",
  "observed_at": "2026-12-25T12:00:00Z",
  "coverage": "synthetic example only; not an actual source",
  "records": [
    {
      "id": "example-preference",
      "category": "preference",
      "project": null,
      "text": "Synthetic example: prefer concise instructions.",
      "status": "active",
      "confidence": "confirmed",
      "evidence": ["synthetic fixture"]
    }
  ]
}
```

说明：示例是测试数据，不可导入真实库。ID 稳定、小写 ASCII，允许字母数字及 . _ -，不使用保留设备名。类别：profile/preference/project/task。project 类别必须带 project ID；其他可空。状态：active/completed/superseded。确认等级：confirmed/inferred。evidence 为最小必要证据描述或用户可访问引用，没有可靠证据时不要伪造。时间须带时区。每条 text 最大 12000 字符；不复制聊天原文或凭据。来源记录只追加、明确修改或标记失效，未出现的记录不是删除命令。

同一 ID 跨来源可能冲突：系统保留各来源版本、显示冲突，不静默覆盖用户已明确修订的选定值。已完成任务不会因旧包回到 active。若用户明确要求重启任务，通过 correct 更正。forget 是永久排除标记，历史记录仍可按用户确认另行处理。恢复仅限历史中存在的版本，预览后确认。
