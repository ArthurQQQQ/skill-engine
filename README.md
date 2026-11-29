[English](README.md) · [简体中文](README.zh-CN.md)

![Skill Editor — Find, compare, and maintain agent skills](assets/skill-editor-cover.png)

Skill Editor is a local workspace for choosing, comparing, and maintaining Agent Skills. Browse your library, inspect what overlaps, and prepare a specific version for the Agent you use.

[Download the Candoki v11 source ZIP](skill-editor-agent-workbench-2026-11-29.zip) · [SHA-256](skill-editor-agent-workbench-2026-11-29.zip.sha256) · [Previous v10 snapshot](skill-editor-agent-workbench-2026-11-28.zip)

## What you can do today

| Need | What Skill Editor does |
| --- | --- |
| Find a skill | Browse your local library and the curated catalog, or search public sources. Start from a task to see suggested skills and gaps. |
| Understand overlap | Compare instructions and inspect cited evidence for scope overlap, delegation, complementary roles, or conditional conflicts. Automated checks flag signals such as matching names and descriptions. |
| Install from Candoki | Open the local installer from a release with a reviewed package and a supported license. Check the exact upstream commit, files, and target before confirming. |
| Add or update a skill | Check directory evidence for Codex, Claude Code, Cursor, and OpenCode. Preview an exact version and its destination, then use version backups to recover a previous managed installation. |

The relationship view includes reviewed evidence and static checks. Choosing which skill to keep still requires review. A scan can show additions and changes since a previous scan. The original install date of existing skills may be unknown, while installs managed by the app record timestamps internally.

## Candoki catalog installation

The November 29 snapshot includes the Candoki v11 website source, its pinned catalog, the matching Skill Editor companion, and Codex Skill Finder 0.1.1. Build instructions are in `candoki/README.md` and the plugin setup is in `candoki/docs/codex-skill-finder.md` inside the ZIP. [Companion download](https://candoki.com/downloads/candoki-skill-editor-2026-11-29.zip) · [Codex plugin download](https://candoki.com/downloads/candoki-skill-finder-marketplace-0.1.1.zip)

To start the companion, run this command with Python 3.9 or later from the extracted `skill-engine` directory.

```sh
python3 -m skill_editor.server --port 8766
```

Keep it running, then open a reviewed release and choose **Install on this device**. Select an Agent, review the pinned version, local preflight, and target, then confirm. [Live Candoki](https://candoki.com)

## What we verified

The November 9, 2026 release passed 258 backend and 33 frontend checks. Desktop and mobile checks covered Agent selection, local search, previews, and preflight. An isolated run installed version A, updated to B, and restored A.

The v11 candidate passed 83 Node/SQLite tests, 26 site Python tests, and 301 companion Python tests. An isolated installation of the reviewed Theme Factory release was discovered by Codex, and Skill Finder completed a real Codex catalog query. All three outputs passed in one controlled Sort a list comparison. Codex read the pinned definition in both the published and prerelease Skill conditions. GitHub sign-in and moderation still need production configuration and live acceptance. [Published comparison](https://candoki.com/?skill=sort-a-list&version=1.0.0)

## Run locally

For the full workbench, use Python 3.9+, Node.js 22.12+, and npm from the extracted `skill-engine` directory. The expanded repository directories on `main` are an earlier snapshot.

```sh
cd prototypes/skill-flow
npm ci
npm run build
cd ../..
python3 -m skill_editor.server --port 8766
```

Open [the workspace](http://127.0.0.1:8766/). To create your local index, open [Maintenance](http://127.0.0.1:8766/maintenance/) and choose the rescan action. In Maintenance, open **Relationships** or select two skills to compare their evidence. Your library and task history are stored locally.
