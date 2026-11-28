[English](README.md) · [简体中文](README.zh-CN.md)

![Skill Editor 封面](assets/skill-editor-cover.png)

Skill Editor 是一个本地 Agent 技能工作台。你可以查找、比较和维护技能，了解哪些用途有重叠，再把选好的版本交付给指定 Agent。

[下载 11 月 28 日完整源码 ZIP](skill-editor-agent-workbench-2026-11-28.zip) · [SHA-256](skill-editor-agent-workbench-2026-11-28.zip.sha256)

## 现在能做什么

| 需求 | Skill Editor 提供的能力 |
| --- | --- |
| 找到适合的技能 | 浏览本地库、精选目录和公开来源。按任务查看推荐组合与缺口。 |
| 看懂技能之间的关系 | 对照技能原文和引文，查看用途重叠、委派、互补或条件性冲突。自动规则提示同名、相同描述等线索。 |
| 从 Candoki 安装 | 从具有已审核安装包和受支持许可的版本打开本机安装页。确认前核对固定提交、文件和目标目录。 |
| 安装或更新 | 查看 Codex、Claude Code、Cursor、OpenCode 的目录证据。预览具体版本与目标目录，必要时从应用管理的历史版本恢复。 |

关系页显示经过审阅的证据和静态规则检查。保留哪项仍需人工判断。扫描可以看到较上一次盘点有哪些新增或变化。外部技能的初次安装时间可能未知，应用管理的安装在内部保存时间和版本记录。

## Candoki 目录安装

11 月 28 日源码包包含 Candoki v10 网站源码、固定版本目录、配套的 Skill Editor 伴侣，以及 Codex Skill Finder 的源码与 Marketplace 安装包。包内 `candoki/README.md` 提供构建说明，`candoki/docs/codex-skill-finder.md` 提供插件安装步骤。[伴侣下载](https://candoki.com/downloads/candoki-skill-editor-2026-11-28.zip) · [Codex 插件下载](https://candoki.com/downloads/candoki-skill-finder-marketplace-0.1.0.zip)

在解压后的 `skill-engine` 目录中，用 Python 3.9 或更高版本启动本机伴侣。

```sh
python3 -m skill_editor.server --port 8766
```

保持伴侣运行，在已审核版本页点 **Install on this device**。选择 Agent，核对固定版本、本机预检和目标目录后再确认。[Candoki 正式站](https://candoki.com)

## 已验证的使用效果

2026 年 11 月 9 日版通过 258 项后端和 33 项前端检查。桌面和手机均检查了 Agent 选择、本地搜索、版本预览和安装预检。隔离环境走通了安装 A、更新 B、恢复 A。

v10 通过 76 项 Node／SQLite 回归、301 项伴侣测试和 13 组浏览器验收。正式目录中的 Theme Factory 固定版本已在隔离目录安装，Codex 发现了匹配的定义。Skill Finder 也完成了一次真实 Codex 目录查询。GitHub 登录与审核仍待生产配置和正式验收。已安装 Skill 的实际调用与任务产物另行验证。

## 本机运行

完整工作台需要 Python 3.9+、Node.js 22.12+ 和 npm。请在解压后的 `skill-engine` 目录操作。`main` 下展开的源码目录是较早快照。

```sh
cd prototypes/skill-flow
npm ci
npm run build
cd ../..
python3 -m skill_editor.server --port 8766
```

打开 [本地工作台](http://127.0.0.1:8766/)。首次使用，到 [高级维护](http://127.0.0.1:8766/maintenance/) 点击重新扫描。进入「关系」或选中两项比较，可查看原文证据。本地技能库和任务记录保存在本机。
