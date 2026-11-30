# 协作与贡献指南（CONTRIBUTING）

感谢你为 **黄淮学院程序设计社（HHU-ACM）** 贡献代码、题解或文档！为保证团队协作顺畅，请遵循以下规范：

## 1. 提交代码流程

- **拥有仓库 `Write` 权限的成员（如 `2025-group`）**：
  1. 从最新的 `main` 分支切出特性分支（如 `feat/xxx`、`fix/xxx`、`docs/xxx`）；
  2. 完成改动并本地自测后推送分支；
  3. 发起 Pull Request，等待至少 1 位核心成员或队友 Approve 后合并（合并后分支会自动删除）。
- **其他成员 / 新生 / 外部贡献者（如 `2026-freshmen`）**：
  1. 先点击右上角 **Fork** 将目标仓库复制到个人账号下；
  2. 在个人 Fork 仓库的新分支上完成修改；
  3. 向 `HHU-ACM` 原仓库的 `main` 分支发起 Pull Request，按模板填写说明即可。

> 所有公开仓库的 `main` 分支均已开启保护，禁止直接强推（`force push`）。

## 2. Commit 信息规范（推荐 Conventional Commits）

- `feat: 新增 xxx 功能`
- `fix: 修复 xxx 问题`
- `docs: 补充 xxx 题解或文档`
- `refactor: 重构 xxx 模块`
- `chore: 调整构建脚本或依赖配置`

## 3. 安全与脱敏红线

**严禁**在任何提交、Issue 或 PR 中包含：
- 明文密码、API Token、Cookie、SSH 私钥、`.env` 配置文件；
- 服务器管理面板入口地址或内网敏感凭据；
- 含学号、手机号等个人隐私的学生名单数据。
