# Global Claude Instructions

## Available CLI Tools

- `markitdown` — converts files (PDF, DOCX, PPTX, HTML, images, etc.) to Markdown. Installed via pipx.
  - Usage: `markitdown <file>` or `markitdown <url>`
  - When the user asks to read/extract content from a non-text file, prefer `markitdown` over other approaches.
- `hog`: PostHog command line. Prefer the PostHog MCP for data questions; use `hog` for scripts, exporting results to files, or when the MCP is unavailable. Read-only unless the user asks for a change.
