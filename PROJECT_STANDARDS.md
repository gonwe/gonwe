# Project Standards

[English](#project-standards) | [简体中文](#简体中文)

A lightweight maintenance convention for projects maintained by [gonwe](https://github.com/gonwe).

## Repository conventions

| Item | Convention |
| --- | --- |
| Repository name | Short lowercase English name, using kebab-case; keep special names such as the profile and GitHub Pages repository. |
| Description | One concise English sentence describing actual functionality. |
| Topics | Relevant technology, platform and purpose; avoid unrelated tags. |
| Default branch | Prefer main for new projects; migrate existing branches only after checking integrations. |
| README | English first, Simplified Chinese second; describe purpose, setup, features, usage, limitations, and license where applicable. |
| Commits | Conventional Commits: feat, fix, docs, refactor, test, ci, chore, build, perf. |
| Versions | Semantic Versioning (vMAJOR.MINOR.PATCH) for distributable software; keep a meaningful changelog. |
| CI | Test and build on supported branches; separate release workflows from routine documentation changes. |
| Releases | Publish verified artifacts with checksums where appropriate; keep signing keys stable and private. |
| Licensing | Preserve existing licenses and third-party notices. New licenses require the rights holder's approval; no license means no assumed permission to redistribute. |
| Secrets | Never commit credentials, tokens, signing keys, private data or production configuration; use environment variables and secrets. |

## Release checklist

- [ ] Documentation and setup instructions match the implementation.
- [ ] Dependencies and lockfiles are reproducible.
- [ ] Relevant tests and build checks pass.
- [ ] Known limitations and compatibility are documented.
- [ ] Version and release notes match the actual changes.
- [ ] Artifacts are verified; signing and access settings are checked.

## 简体中文

个人项目采用轻量维护规范：仓库名使用小写英文短横线分隔（特殊仓库除外），简介为英文一句话，Topics 描述实际用途及技术栈，新项目默认使用 main。README 英文在前、简体中文在后，按需包含功能、安装、运行、构建、限制和许可证。提交采用 Conventional Commits，软件发布采用语义化版本及真实更新日志。CI 验证构建与测试，发布与文档提交分离。保留现有许可证与第三方授权，不擅自为未授权代码添加许可证，不提交密钥或敏感数据。

发布前检查：文档、可重复构建、测试、兼容性、版本与更新日志、签名及产物校验。旧仓库迁移默认分支或改名之前必须核对部署、软件包、工作流和链接依赖。个人主页、归档仓库与私有学习资料按各自用途维护，不强制添加软件发布流程。
