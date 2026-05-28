# Export Strategy

Use this whenever the user wants outputs in Notion, a tracker, an inbox, or a shareable artifact.

## Principle

Notion is useful but must not be a hard dependency. If Notion auth/API is not available, keep the workflow moving with local files that the user can open, import, or paste.

## User Choice First

When the user asks where to save or how to manage outputs, offer two clear options:

1. **Local files (recommended)**: write Markdown/CSV under `.master-scout/` or the user's chosen application folder. No setup required, stable, private, and importable later.
2. **Notion**: write to the user's Notion Inbox/database/page. Use only if the user prefers Notion and Notion auth/tooling is available or the user is willing to connect it.

Use this wording pattern:

```markdown
你想把结果放哪里？

1. 本地文件（推荐）：不需要授权，先把 Markdown/CSV 稳定保存下来，之后可导入 Notion。
2. Notion：如果你喜欢在 Notion 管理，我会写入 Notion；若未授权，需要先连接。
```

If the user already expressed a preference, do not ask again unless the chosen route fails.

## Output Options

| Option | When to use | Pros | Limits |
|---|---|---|---|
| Notion API/MCP | Auth is available | Direct write, rich pages | Requires user OAuth/API setup |
| Markdown | Default fallback | Simple, durable, easy to edit | Not a database |
| CSV | Tracker/inbox tables | Can import into Notion/Airtable/Sheets | Loses rich sections |
| HTML | Shareable visual report | Opens in browser, can print/PDF | Less editable than Markdown |
| XLSX | Spreadsheet-style planning | Good for deadlines/status | Requires spreadsheet tooling |
| Browser semi-automation | User is logged into Notion in browser | Avoids API token setup | More fragile, needs visible UI |
| Clipboard-ready blocks | User wants manual paste | Fast and low friction | User performs final paste |

## Default Behavior

1. If no preference is known, offer option 1 local files and option 2 Notion.
2. Default to local files when the user says "随便", "你决定", or wants the fastest path.
3. Try Notion only if the user chooses Notion or has already configured it as the destination.
4. If Notion fails with auth/schema errors, do not block. Write local Markdown and CSV, then offer import/paste options.
5. Tell the user exactly where the files are.
6. Offer a clipboard-ready Notion version or browser-assisted paste as the next option.

## Local File Layout

Use this default unless the user has a chosen application folder:

```text
.master-scout/
  profile.md
  programs.csv
  tracker.csv
  results/
    application-plan-YYYY-MM-DD.md
    program-scout-YYYY-MM-DD.md
    reference-scout-YYYY-MM-DD.md
    document-plan-YYYY-MM-DD.md
```

## Notion Import-Friendly CSV Columns

For program trackers:

```csv
Program,School,Country,Degree,Priority,Status,Deadline,Internal Deadline,Tuition,Portfolio,Documents,Next Action,Risk,URL
```

For reference links:

```csv
Title,Source Type,Relevance,Use For,Do Not Copy,Related Project,URL
```

## Clipboard-Ready Notion Output

When auth is unavailable, provide a clean Markdown block with:

- title
- summary callout text
- tables
- checklists
- links

Do not tell the user to manually reconstruct structure. Make it paste-ready.

## Browser Semi-Automation

If the user is logged into Notion in Chrome/browser and asks for no-API writing:

1. Open the target Notion page in the browser automation tool if available.
2. Paste a prepared Markdown block.
3. Ask the user to confirm before destructive edits.
4. Prefer appending new sections over replacing existing content.

Use this only when browser tooling is available and the user accepts UI automation.
