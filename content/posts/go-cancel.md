---
title: "Go 里调用了 cancel，为什么 goroutine 还在跑？"
date: 2027-01-01T09:30:00+08:00
tags: [Go, 并发]
summary: "一个每秒轮询一次的 worker，可能在收到取消信号后又做了一轮工作。问题出在它等下一轮的方式。"
---

假设一个 worker 每隔一秒检查一次队列。它刚开始执行 `time.Sleep(time.Second)`，主程序就调用了 `cancel()`。

这一秒里，worker 依然在睡。如果醒来后第一行就是取任务，它甚至还会多取一个。

## 让等待也能被取消

可以把定时器和取消信号放在同一个 `select` 里。

```go
func poll(ctx context.Context, check func(context.Context)) {
    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            check(ctx)
        }
    }
}
```

现在，如果下一次计时还没到，取消信号就能让 worker 提前结束等待。

## 还有一个容易漏掉的地方

如果计时和取消同时就绪，`select` 仍可能选中计时分支。更常见的情况是，取消时 worker 已经进了 `check`。

所以这里把 `ctx` 继续传给了 `check`。如果里面要查数据库，就用 `QueryContext`，让正在执行的查询也有机会响应取消。

下次排查停机慢，我会先看 goroutine 卡在哪里，再看那个等待点能不能收到取消信号。
