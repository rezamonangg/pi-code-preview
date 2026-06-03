# @rezamonangg/pi-code-preview

> **Pi** extension that renders the last assistant response as a compact, theme-aware markdown and code preview widget above the editor.

[Pi](https://pi.earendil.works) is a terminal UI (TUI) coding agent. When you install this extension, every assistant turn is followed by a clean, syntax-highlighted preview panel so you can read code and formatted output without wading through raw markdown fences.

## Install

```bash
pi install npm:@rezamonangg/pi-code-preview
```

Then reload Pi:

```text
/reload
```

Works immediately — no API keys or config files needed. Once reloaded, every assistant response that contains markdown or fenced code blocks is rendered as a theme-aware preview widget above the editor.

Requires Pi with extension support (`@earendil-works/pi-coding-agent` v0.37.3+ and `@earendil-works/pi-tui`).

## Quick start

Send a prompt that returns a fenced code block and watch the preview widget appear above the editor:

```text
Show me a TypeScript hello-world function with a doc comment
```

You should see a compact, syntax-highlighted panel rendered with your active Pi theme. The widget clears automatically at the start of the next turn.

Preview of the widget in action:

<img src="assets/screenshot.png" alt="pi-code-preview screenshot" width="700">

## What it does

- Shows a preview widget **above the editor** after each assistant turn.
- Hides raw markdown code fences in the preview widget.
- Renders fenced code blocks with Pi's native `highlightCode()` using your active theme colors.
- Styles headings, lists, blockquotes, horizontal rules, links, inline code, and bold text.
- Avoids external ANSI renderers (e.g. `glow`) so tmux/widget rendering stays reliable.
- Clears the preview at the start of the next turn.

## Usage

No command required. Once installed and reloaded, send any prompt that returns markdown or a fenced code block. The transcript stays unchanged, while the preview widget renders a cleaner version above the editor.

Example response content:

**TypeScript**

````markdown
## Example

```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}
```
````

**Python**

````markdown
## Example

```py
def greet(name: str) -> str:
    return f"Hello, {name}!"
```
````

Rendered preview:

<img src="assets/screenshot-python.png" alt="Python preview example" width="700">

**YAML**

````markdown
## Example

```yaml
name: greet
inputs:
  name:
    type: string
    required: true
```
````

Rendered preview:

<img src="assets/screenshot-yaml.png" alt="YAML preview example" width="700">

## Known limits

- Original assistant message remains in the transcript; Pi core does not let an extension hide already-streamed markdown fences there.
- Preview is line-limited to keep the editor usable.
- Tables are shown as wrapped text, not full table layout.
- Very long code lines are truncated to fit the widget width.
