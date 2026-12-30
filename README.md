<h1 align="center">project-state-skill</h1>

<p align="center"><strong>把当前事实、接手点和可复用经验留在项目里。</strong></p>

<p align="center">
  <a href="https://agentskills.io/specification"><img alt="Agent Skills format" src="https://img.shields.io/badge/Agent%20Skills-Format-20242C?style=flat-square"></a>
  <a href="./skills/project-state/SKILL.md"><img alt="Markdown project state" src="https://img.shields.io/badge/Markdown-Project%20State-087F5B?style=flat-square&logo=markdown&logoColor=white"></a>
  <a href="./skills/project-state/SKILL.md"><img alt="SKILL.md" src="https://img.shields.io/badge/Format-SKILL.md-27589B?style=flat-square"></a>
</p>

<p align="center">
  <a href="#用途">用途</a> · <a href="#安装">安装</a> · <a href="#使用示例">使用示例</a> · <a href="./skills/project-state/SKILL.md">SKILL.md</a>
</p>

<!-- 仓库公开后替换 OWNER，并取消下面一行的注释，即可显示实际 Stars。
[![GitHub Stars](https://img.shields.io/github/stars/OWNER/project-state-skill?style=flat-square&logo=github&label=Stars)](https://github.com/OWNER/project-state-skill/stargazers)
-->

---

## 用途

为研究、探索和跨会话开发维护一份项目内的 Markdown 记忆。新会话、上下文压缩后或子任务接手时，先读当前状态，再按需查看相关笔记。

| 需要记住的事 | 记录方式 |
| --- | --- |
| 怎么启动、验证、升级 | 记下已验证的命令、适用环境和入口。 |
| 哪些小坑值得记、哪些 Skill 用得上 | 记录已验证的替代操作，以及 Skill 的名称和适用场景。 |
| 当下要保留哪些旧行为 | 记录兼容或直接替换的决定、真实需要支持的版本、生效范围和期限。 |
| 项目偏好怎么留给下次 | 记录已确认的项目约定，也可以接收 `rust-modular-design` 写入的 Rust 风格偏好。 |
| 旧状态为什么变了 | 从历史汇总找到当天记录，按需追查。 |

```text
.project_state/
├── STATE.md             当前事实、项目约定和接手点
├── setup.md             按需拆出的主题笔记
├── HISTORY.md           每个主题只保留最新汇总条目
└── history/
    └── YYYY-MM-DD.md    同日变更集中记录，可追加也可改写
```

从 `STATE.md` 开始即可。主文件直接替换过时条目。`HISTORY.md` 用最新摘要覆盖同一主题的旧摘要，并链接到按日期存放的记录。主题文件和历史目录按需创建。

## 安装

### 让 AI 安装

把仓库链接或下载后的本地路径发给你的编码助手，再复制这句话：

```text
请从我提供的仓库中安装 skills/project-state/ 到当前客户端的 Skill 目录，并确认可以选用 project-state。
```

### 手动安装

下载并解压本仓库，把 `skills/project-state/` 整个文件夹复制到所用客户端的 Skill 目录，保留目录名及其中的 `SKILL.md`。

## 使用示例

以下用 `$project-state` 展示 Codex CLI 或 IDE 的显式调用。其他客户端按各自的方式选用该 Skill，或先提供 `SKILL.md` 再发送同样的任务描述。

**建立项目状态**

```text
$project-state 为这个项目初始化项目状态。把已验证的启动和测试命令、
当前阻塞，以及适用的 Skill 记进去。也记一下当前 PowerShell 找不到 grep，
改用 rg 能完成同样的搜索。
```

**在新会话继续开发**

```text
$project-state 先读当前状态，再接手配置格式迁移。希望确认旧格式要不要
保留，以及决定适用于哪些文件。如果决定绑定到相关文件最近一次提交，
提交变化后请重新确认。实施后更新当前状态，并记录当天的变更。
```

希望普通新会话也在接手时先读状态，可以在项目说明文件（如 `AGENTS.md`）中加入这句。

> 接手本项目时，先阅读 `.project_state/STATE.md`，再按当前任务读取关联笔记。
