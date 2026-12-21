---
{
  "id": "source-wechat-20261221-taotian-sre",
  "title": "淘天 SRE Agent 实践：75% 的应用全托管，是怎么做到的？",
  "status": "draft",
  "summary": "从一次任务创建全失败的发布事故，看淘天如何让值班 Agent 查证原因、判断能否回滚，再用新请求验收恢复效果。",
  "preview": [
    {
      "label": "问题",
      "text": "发布平台显示回滚完成，值班人员凭什么判断用户已经可以正常创建任务？"
    },
    {
      "label": "目标",
      "text": "把故障诊断、执行授权和业务验收分开，每一步都要有可核对的证据。"
    }
  ],
  "technologies": [
    "tech-root-cause-analysis",
    "tech-metric-definition",
    "tech-execution-trace"
  ],
  "type": "article",
  "url": "https://mp.weixin.qq.com/s/Rs1BfSncxsSYhXgeaSvK7w",
  "receivedAt": "2026-12-21",
  "designs": [
    "design-batch-risk-review",
    "design-alert-type-backtest",
    "design-recovery-preflight",
    "design-frozen-incident-evidence-replay",
    "design-diagnostic-path-pruning",
    "design-repair-reward-calibration"
  ],
  "archive": {
    "status": "saved",
    "file": ".pocket/wechat-rs1bfs-20261221/original.html",
    "capturedAt": "2026-12-21",
    "completeness": "checked"
  }
}
---

## 问题与目标

17:12:01，刚发布的服务连续收到 7 次创建任务的请求，全部失败。17:15:30，值班 Agent 对照发布记录、失败请求和多台实例的日志，定位到新版本引用了一个未注册的模型配置。17:16:24，两个正式环境都完成了回滚。

从告警到回滚用了 4 分 23 秒。要知道用户何时能重新创建任务，还得看回滚后的新请求。团队随后通过业务指标确认任务创建恢复成功，配置缺陷仍需单独修复。

## 方案怎么做

先选对比较对象。另一次排查中，约 28% 的机器 CPU 使用率偏高。Agent 把同一时段的应用实例映射到宿主机，比较负载相近、处理器型号相同的两组机器。两组频率上限相同，实际运行频率却差了一截。高占用组按需调频，实测只有 1.92～3.00 GHz，另一组维持在 3.74 GHz。只看应用负载和硬件规格，很容易漏掉运行策略的差异。

发布期间也要持续比较。首批机器刚上线时指标平稳，随后新版本的整堆垃圾回收明显比旧版本频繁。即便还没查清全部原因，也有依据建议暂停扩大发布。执行前还要重新检查故障是否持续、操作对象是否冲突、剩余容量是否足够。执行后再看用户请求有没有成功。

值班记录还能用来训练下一版模型。团队直接用最终找到根因的长记录训练，排查超时率从 3.5% 升到 12%～16%。他们随后清理重复查询，保留支撑结论的关键步骤，用历史工具返回和文件快照回放调查，同时检查诊断正确率、轮次和超时率。

## 适用条件与取舍

自动值班需要能关联版本、实例和业务请求，也需要明确哪些操作已获授权。缺少容量数据或无法确认当前是否允许变更时，应转人工处理。即便回滚成功，临时限流等措施也要逐项解除并复查。

据淘天团队披露，75% 指生产应用中已由 Agent 全托管值班的比例。2026 年双十一期间，团队统计了 1411 个盯盘事件，诊断正确率约 93%。这两项数据都无法推出有多少故障由 Agent 独立恢复。
