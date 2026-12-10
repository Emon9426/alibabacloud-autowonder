# AutoWonder 协作与提交规范

> 适用范围：所有向本仓库提交代码、文档或其他资产的人员。
> 目标：多人并行开发时不互相阻塞、不覆盖他人工作，`main` 分支随时可发布。

## 1. 分支模型：单主干 + 短生命周期工作分支

- 仓库只有一个长期分支 `main`，它必须"随时可发布"，且**只能通过 Pull Request 合入，禁止直接 push**。
- 所有开发在从最新 `main` 切出的工作分支上进行，合入后立即删除：

  ```bash
  git fetch origin
  git checkout -b feat/xxx origin/main
  ```

### 1.1 分支命名

- `feat/xxx` 新功能；`fix/xxx` 缺陷修复；`docs/xxx` 纯文档；`refactor/xxx` 重构（不改行为）
- `perf/xxx` 性能优化；`test/xxx` 测试补充；`chore/xxx` 构建、依赖、CI 等例行变更
- `release/x.y.z` 发布准备；`hotfix/x.y.z` 生产紧急修复
- 有关联 Issue 时带上编号：`feat/123-dispatch-retry-policy`
- 只用小写字母、数字、连字符，不用中文和下划线

### 1.2 分支生命周期

- 从最新 `main` 切出，生命周期建议不超过 5 个工作日，超期应拆分或勤加同步。
- 个人工作分支允许 rebase 和 `push --force-with-lease`。
- `main`、`release/*`、`hotfix/*` 分支永远禁止 force-push 和删除。

## 2. 提交信息规范（Conventional Commits）

每条提交信息格式：

```text
<type>(<scope>): <subject>

[body：解释动机与权衡（why），不复述 diff（what）]
[footer：Issue 引用或 BREAKING CHANGE]
```

### 2.1 type 取值

- `feat`：新功能
- `fix`：缺陷修复
- `docs`：文档变更
- `refactor`：重构（不改变行为）
- `perf`：性能优化
- `test`：测试补充与修正
- `build`：构建、依赖、版本文件变更
- `chore`：例行维护
- `ci`：CI 配置变更
- `revert`：回滚提交

`scope` 可省略，建议取值参考项目模块：`scheduler`、`executor`、`frontend`、`deploy`、`docs`、`release` 等。

### 2.2 书写要求

- `subject` 中英文均可，简明扼要；英文用祈使语气（"add" 而非 "added"）；结尾不加句号。
- `body` 每行不超过 72 字符。
- footer 常用项：`Closes #123`（合并自动关闭）、`Refs #45`、`BREAKING CHANGE: <说明>`。

### 2.3 示例

```text
feat(scheduler): 任务分发支持重试策略配置

调度器此前对失败分发固定重试 3 次。现在允许在调度配置中声明
retryPolicy（fixed/none），并将每次重试记录到分发日志。

Closes #142
```

### 2.4 提交粒度

- 一个提交只做一件事，逻辑独立的变更拆成多个提交。
- 格式化与逻辑变更必须分开提交，否则 review 无法评估。
- "fix various issues" / "update" 这类大杂烩提交不可接受。
- 建议用 `git add -p` 按块暂存。

### 2.5 历史整理

- 个人分支合入前可自由整理（squash、reword、reorder）。
- 合入 `main` 默认使用 **Squash Merge**：工作分支的零碎提交压成一个干净提交，保持主干历史线性。
- `release/*` 与 `hotfix/*` 分支使用普通 merge，保留修复轨迹。

## 3. Pull Request 流程

1. push 工作分支并创建 PR，描述"做了什么、为什么、如何验证"（附截图或日志更佳）。
2. 至少 1 名评审人（reviewer）批准，所有讨论（comment）解决后才可合并。
3. PR 应小而聚焦，建议单次实质改动不超过约 400 行；大变更先开 Issue 对齐设计。
4. 合并后删除工作分支。

## 4. 同步与冲突

- 每天开始工作前同步主干：`git fetch origin && git rebase origin/main`。
- 冲突在自己分支上解决后再请求评审，不把冲突丢给评审人。
- 他人正在评审（review）的分支不要 force-push；确需 push 先在 PR 里说明。

## 5. 版本与发布

- 版本号遵循语义化 `X.Y.Z`，与根目录 `VERSION` 文件和 `CHANGELOG.md` 保持一致。
- 常规发布：从 `main` 切出 `release/x.y.z` → 定版（更新 `VERSION` 与 `CHANGELOG.md`）→ 打 tag `v x.y.z` → 合回 `main`。
- 紧急修复：从问题版本 tag 切出 `hotfix/x.y.z` → 修复并验证 → 发布新补丁版本 → 同时合回 `main`。

## 6. 分支保护建议（GitHub 仓库设置）

- `main`：要求 PR 合入；至少 1 个批准；禁止 force-push 与删除；要求状态检查（如有 CI）通过后合并。
- 可选：配置 `CODEOWNERS` 指定关键目录（如 `docs/`、`scripts/`）的必审人员；开启 merge queue 避免合并竞争。

## 7. 安全红线

- **严禁提交任何密钥**：AccessKey/Secret、token、密码、私钥、内网地址等，一律使用环境变量或密钥管理服务注入。
- 密钥一旦误提交，视同泄漏：立即作废并轮换，然后再清理历史。
- 不提交构建产物、IDE 本地配置；超过 1MB 的二进制先评估是否改用 Git LFS。

## 8. 快速参考

```bash
git fetch origin                                   # 1. 同步
git checkout -b feat/xxx origin/main               # 2. 切分支
# ... 开发，小步提交（git add -p && git commit）      # 3. 开发
git fetch origin && git rebase origin/main         # 4. 合入前同步
git push -u origin feat/xxx                        # 5. 推送
# 6. 创建 PR → 评审 → Squash Merge → 删除分支
```
