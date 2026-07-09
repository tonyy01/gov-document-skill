# gov-document-skill

A [Claude Code](https://claude.ai/code) skill for formatting Chinese government documents (党政机关公文) in compliance with **GB/T 9704-2012** — the national standard for official document formatting in China.

## Features

- **15 document types** covered: 决议, 决定, 命令, 公报, 公告, 通告, 意见, 通知, 通报, 报告, 请示, 批复, 议案, 函, 纪要
- **Precise formatting** — page setup, margins, fonts, line spacing, headers, and page numbers per GB/T 9704-2012
- **Document templates** — ready-to-use templates for the most common document types
- **Common phrases** — a curated phrase bank covering openings, transitions, and closings for each document type
- **Mixed Chinese/English typesetting** — rules for handling CJK + Latin text in the same document

## Included Files

```
gov-document/
├── SKILL.md                          # Skill definition with full spec reference
├── references/
│   ├── formatting-reference.md       # Detailed formatting parameters
│   ├── common-phrases.md             # Phrase bank for official writing
│   ├── template-request.md           # 请示 (Request for Instructions)
│   ├── template-response.md          # 批复 (Official Response)
│   ├── template-report.md            # 报告 (Work Report)
│   ├── template-notice.md            # 通知 (Notice / Notification)
│   ├── template-minutes.md           # 纪要 (Meeting Minutes)
│   └── template-letter.md            # 函 (Official Letter)
└── examples/                         # Reserved for future examples
```

## Installation

### Using gh (recommended)

```bash
gh plugin install https://github.com/tonyy01/gov-document-skill
```

### Manual installation

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/gov-document

# Copy files from this repository
cp -r SKILL.md references examples ~/.claude/skills/gov-document/
```

## Usage

In Claude Code, mention any of the following keywords to activate the skill:

- 公文 / 红头文件 / 党政机关公文
- GB/T 9704
- 请示 / 报告 / 通知 / 函 / 纪要 / 批复 / 通报 / 公告 / 通告 / 意见 / 决定 / 决议 / 命令 / 公报 / 议案
- 公文排版 / 公文模板 / 公文写作规范

Simply describe what kind of document you need, and Claude will guide you through the structure and formatting.

## Document Types

| Type | Direction | Purpose |
|------|-----------|---------|
| 请示 | Upward | Request instructions from higher authority |
| 报告 | Upward | Report work status to higher authority |
| 通知 | Downward | Deploy work, notify regulations, appoint personnel |
| 批复 | Downward | Reply to a request for instructions |
| 函 | Parallel | Correspondence between non-subordinate agencies |
| 纪要 | Internal | Record meeting decisions and discussions |
| 意见 | Omnidirectional | Express opinions on important matters |
| 决定 | Downward | Make decisions on major issues |
| 决议 | Downward | Decisions made by meetings |
| 命令 | Downward | Compulsory administrative orders |
| 公报 | Public | Public announcements of important information |
| 公告 | Public | Announce matters to the public at home and abroad |
| 通告 | Public | Announce matters within a certain scope |
| 通报 | Downward | Circulate notices of commendation or criticism |
| 议案 | Parallel | Proposals submitted to legislative bodies |

## License

[CC BY-NC 4.0](LICENSE) — Attribution-NonCommercial 4.0 International
