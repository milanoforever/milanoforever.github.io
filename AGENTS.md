# GitHub 账号约束

本仓库及其所有 worktree 仅允许使用 `milanoforever` 身份提交、推送、创建或合并 PR、管理 Issues 及执行其他 GitHub 仓库操作。

## 操作前核验

- 提交前，在当前 worktree 用 `git var GIT_AUTHOR_IDENT` 和 `git var GIT_COMMITTER_IDENT` 核对实际署名及邮箱，确认均属于 `milanoforever`。
- 推送前，用 `git remote get-url --push origin` 核对目标仓库为 `milanoforever/milanoforever.github.io`。使用 SSH 时，对该地址实际使用的主机或别名执行 `ssh -T`，确认 GitHub 回显 `Hi milanoforever!`。
- 使用 GitHub CLI 前，在与实际命令相同的工作目录和认证环境下执行 `gh api user --jq .login`，确认返回 `milanoforever`。使用其他 API 客户端、插件或网页时，分别在对应会话核对当前登录账号。
- Git 署名、SSH 和 GitHub API 各自独立。不能用其中一项的结果推断其他身份，也不能只看已登录账号列表。

## 身份异常

身份不符、无法确认或缺少登录时，停止相关操作并报告。禁止回退到其他账号，即使其拥有协作者权限。未经明确授权，不得修改全局账号配置、添加协作者或改变仓库权限。

身份校验不授予合并或发布权限。远端交付走任务分支和 PR，禁止直推主分支。
