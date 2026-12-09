# 备份备注（andrej-karpathy-skills）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频来源：https://weixin.qq.com/sph/Am7P45IdFy （微信视频号「GitHub 近期最火的 10 个 skill」第 01 项）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/multica-ai/andrej-karpathy-skills |
| 备份仓库 | https://github.com/cenjinqing/jscode_andrej-karpathy-skills |
| 关系 | fork |
| 许可证 | 未声明（仓库内无 LICENSE 文件） |
| 星标 | 239,510（2026-12-09 查询） |
| 体积 | 约 0.1 MB |
| 语言 | Markdown（单个 CLAUDE.md + skills/） |
| 分支 / tag | 上游 1 / 1，备份 1 / 1 |

## 用途

先澄清需求再动代码，减少 AI 乱改。单个 CLAUDE.md 文件派生自 Andrej Karpathy 的观察总结，可直接放进项目的 agent 配置里。

## 审计结论

仓库仅 Markdown 文本（CLAUDE.md、CURSOR.md、EXAMPLES.md、skills/），无脚本、无安装钩子、无网络外发。**干净**。

## 风险与注意事项

无 LICENSE 文件，二次分发请先联系作者确认授权。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/multica-ai/andrej-karpathy-skills.git
git fetch upstream && git merge upstream/main
```
