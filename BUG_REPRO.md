# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一次遥测状态写入因序列化冲突开始退避，调用方随后取消了 context，但服务仍等到计时结束，还可能新开事务继续尝试。请修复生产代码中的取消传递：上游结束后，等待和重试都应当马上终止。取消场景的测试文件不可修改，也不得跳过计时检查或降低对事务次数的要求。

## 含 Bug 版本

- 仓库：vance1028/orbitrelay-09
- 仓库地址：https://github.com/vance1028/orbitrelay-09.git
- parent SHA：25b81c1b653e9238042a56bf8b1e1e6deed22ada

## 复现步骤

```bash
git clone -- https://github.com/vance1028/orbitrelay-09.git bug-repro
cd bug-repro
git checkout --detach 25b81c1b653e9238042a56bf8b1e1e6deed22ada
go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.00077514s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.57s)
FAIL
FAIL	satlink-command-center/internal/integration	1.576s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.007317026s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.33s)
FAIL
FAIL	satlink-command-center/internal/integration	1.462s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

一次遥测状态写入因序列化冲突开始退避，调用方随后取消了 context，但服务仍等到计时结束，还可能新开事务继续尝试，并且这一结果要由 TestTransactionRetryStopsDuringBackoff 的原始断言直接证明。该命令在固定 main 上应为 red，在被测模型结果的独立 post_fix 会话中应为 green；相关生产路径继续可用，现有测试内容保持原样。
