# subagent 扩展修改记录

文件路径：`~/.pi/agent/extensions/subagent/index.ts`

## 改动

```diff
- const MAX_PARALLEL_TASKS = 8;
+ const MAX_PARALLEL_TASKS = 10;

- const MAX_CONCURRENCY = 4;
+ const MAX_CONCURRENCY = 8;
```

## 原因

ai-news-radar skill 需要同时并行 10 个 collector（5 AI + 5 财经），
原默认值 8 会导致分两批执行。改为 10 后可一次性全部并行。
