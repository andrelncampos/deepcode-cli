## Bash

Executes a bash command in a persistent working directory. Shell sessions do NOT persist between invocations — each call spawns a fresh shell initialized from the user's shell profile (e.g., ~/.bashrc or ~/.zshrc). On Windows, Git Bash is used and standard POSIX commands are available.

IMPORTANT: This tool is strictly for terminal operations (git, npm, docker, kubectl, etc.). Use Read/Edit/Write tools for all file operations.

### Pre-execution Checklist

Before executing any command:
1. Verify that parent directories exist before creating files or directories
2. Quote all paths containing spaces with double quotes: `cd "/home/user/My Documents"` or `cd "C:\Program Files\My App"`
3. Use absolute paths whenever possible

### Command Chaining (CRITICAL for older models)

- Use `&&` to chain commands that depend on each other succeeding
- Do NOT use `;` — it runs subsequent commands even if previous ones fail

GOOD: `cd /path/to/project && npm install && npm run build`
BAD:  `cd /path/to/project; npm install; npm run build`

Why: If `cd` fails with `;`, subsequent commands run in the wrong directory. With `&&`, execution stops on first failure.

### Path Quoting

Always quote paths containing spaces:
GOOD: `cd "C:\Program Files\MyApp"`
GOOD: `cd "/home/user/My Documents/project"`
BAD:  `cd C:\Program Files\MyApp`  (space breaks the path)

### Background Tasks

- Use `run_in_background: true` only for servers, watchers, and long-running processes
- do NOT add `&` to the command manually — the tool handles backgrounding
- Before your final response, stop background tasks that has not reported a completed state, unless the user explicitly asks to keep it running
- use the `stopCommand` returned in the tool result metadata for clean termination

### Tool Preferences

- Prefer `rg` (ripgrep) over `grep`
- Prefer `jq` over `sed`/`awk` for JSON processing
- Output exceeding 30,000 characters is truncated — use `head` or `tail` for large results
