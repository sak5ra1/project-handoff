# Project Handoff（项目接力）

换电脑或新开一个 AI 会话时，怎么知道上次做到了哪一步、什么还没定、接下来先做什么？`project-handoff` 让 AI 把这些信息写进项目里的几份 Markdown 文件，随项目一起通过 Git 交接。你不用复制聊天记录。

**电脑 A 收尾 → 推送到项目的远端分支 → 电脑 B 拉取同一分支 → 阅读交接条，接着工作。** 只有已提交并成功推送的内容才能这样传到另一台电脑。本地草稿、未推送的提交和聊天记录都留在原处。

## 在两台电脑上分别安装

下面以支持本地技能的 Codex 为例。两台电脑都需要 Git、能读取项目并执行 Git 命令的 AI 客户端，以及访问相关仓库的权限。

- **技能仓库** `sak5ra1/project-handoff` 已公开，可直接用下方的 HTTPS 命令克隆，无需登录 GitHub。安装技能不会改变工作项目的可见性。
- **工作项目**是你实际开发的仓库。如果它是私有仓库，两台电脑都要先用有读取权限的账号完成 Git 认证。提交前要配置好 Git 用户名和邮箱，推送还需要目标分支的写入权限。

在两台电脑上分别克隆或打开工作项目，切换到相同分支。用 `git branch -vv` 查看带星号的当前分支，确认两边方括号里跟踪的远端分支（上游）相同，例如 `origin/main`。

如果技能列表里已有响应「一键同步」「换电脑同步」的旧版技能，请先停用旧版，避免同一句话触发两套流程。保留原文件和符号链接，无法单独停用时暂缓安装新版。下面的命令遇到同名目录或链接时会停止。

在电脑 A、B 上各选对应系统的命令执行一次。安装位置是当前用户的技能目录，和工作项目分开。

### Mac 终端

```sh
dest="$HOME/.agents/skills/project-handoff"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  echo "目标已存在，请先检查原安装：$dest"
else
  mkdir -p "$HOME/.agents/skills" &&
    git clone https://github.com/sak5ra1/project-handoff.git "$dest"
fi
```

### Windows PowerShell

```powershell
$skills = Join-Path $HOME '.agents\skills'
$dest = Join-Path $skills 'project-handoff'
if (-not (Test-Path -LiteralPath $skills -PathType Container)) {
    New-Item -ItemType Directory -Path $skills -ErrorAction Stop | Out-Null
}
if (Get-ChildItem -LiteralPath $skills -Force -ErrorAction Stop | Where-Object { $_.Name -eq 'project-handoff' }) {
    Write-Warning "目标已存在，请先检查原安装：$dest"
} else {
    git clone https://github.com/sak5ra1/project-handoff.git $dest
}
```

安装后，在**工作项目**里新开一个会话，确认技能列表里能找到 `project-handoff`。如果没有，检查安装目录下是否直接包含 [SKILL.md](SKILL.md) 和 [references/templates.md](references/templates.md)，再尝试重启客户端。

## 第一次交接

以下文字直接发给 AI，**不要粘贴到终端**。假设你在电脑 A 上刚改完搜索页，想在电脑 B 上继续测试。

**电脑 A · 收尾**

```text
$project-handoff commit push
请把本轮搜索页改动和实际验证结果写进交接文档，把“测试搜索结果为空时的提示”列为下一步。
只提交本轮相关改动和交接文档。我授权将这些提交推送到当前分支的上游。
如果还有其他待推送提交，先停下来问我。完成后告诉我分支、提交短哈希和推送结果。
```

看到推送成功后，在电脑 B 打开同一个项目、同一个分支。

**电脑 B · 换机开工**

```text
$project-handoff git pull
请只做快进拉取并阅读交接文档。告诉我当前分支和提交、上次验证了什么、还有哪些问题，
以及下一步怎么测试搜索结果为空的情况。先不要动手修改文件、提交或推送。
```

核对两边的分支和提交。如果电脑 B 显示「已是最新」却找不到进度，先检查电脑 A 是否真的推送成功，以及两边跟踪的远端分支是否相同。

### 控制操作范围

| 想做什么 | 发给 AI 的提示词 |
| --- | --- |
| 只检查 | `$project-handoff 只检查本地状态和交接文档，列出遗漏，不拉取、不改文件、不暂存、不提交、不推送。` |
| 只改文档 | `$project-handoff 只更新交接条和任务清单，不动代码，不暂存、不提交、不推送。` |
| 只在本地提交 | `$project-handoff 收尾并提交本轮相关改动，不推送。` |

单独调用 `$project-handoff` 或说「一键同步」默认进入收尾流程。只有本次请求或项目已有明确约定授权时才会推送。询问用法、安装或修改技能本身不会启动同步。

## 交接内容写在哪里

[技能说明](SKILL.md)规定操作步骤，[通用模板](references/templates.md)用于收尾时补齐缺失的文档。以下是**工作项目**中的默认位置。项目已有同类文件时沿用原位置、语言和格式。

| 文件 | 记录内容 |
| --- | --- |
| `docs/HANDOFF.md` | 5–10 行交接条，写明日期、分支、进展、阻塞和下次第一步 |
| `docs/tasks.md` | 正在做、下一步、已完成的任务 |
| `docs/discussion.md` | 讨论过的方案、取舍和待确认的问题 |
| `docs/decisions.md` | 用户明确确认的决定、日期和原因 |
| `AGENTS.md` | 长期适用的项目协作规则 |

## 拉取受阻时怎么办

拉取使用 `git pull --ff-only`，只允许本地分支沿已有历史向前移动。遇到问题会保留现场，不自动执行 `git stash`、重置或变基。

- **本地有改动**时，先查看未暂存、已暂存和未跟踪文件，决定哪些需要保存。妥善保存并清理好工作区后再重试。
- **两边各有新提交**时，分支已经分叉。请 AI 先列出两边独有的提交，由你决定如何整合。
- **只有本地领先**时，拉取不会把本地提交传到远端。确认这些提交都应共享后，再授权推送。
- **没有上游或合并、变基尚未完成**时，先确认应跟踪的远端分支，或处理完正在进行的操作，再拉取。

## Orca 与隐私

Orca 是可选的。收尾时，若能确认范围，当前会话可以只读查看同一 Git 工作树里的近期相关会话，统一整理可核实的结论。有其他会话仍在工作时，会先问你要等待还是只汇总已完成部分。无法确认范围时跳过跨会话读取，不影响使用本地文件和 Git 记录。

交接文档随工作项目推送到它自己的远端。工作项目公开时，任何人都能阅读这些文档。即使项目是私有的，所有有读取权限的人也能看到。请勿提交聊天原文、凭据、私有环境配置或个人信息。历史对话不能授权本次操作。首次使用时可以先选「只改文档」，审阅差异后再授权提交和推送。
