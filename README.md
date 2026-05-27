# startpage

A keyboard-driven browser startpage that looks and feels like a terminal. Single HTML file.

## How it works

Type a command key and press `Enter` to navigate. Every keystroke is a shortcut — no mouse needed.

```
a        → claude.ai
g        → github.com
y        → youtube.com
```

### Fuzzy open

If what you type isn't an exact key, the page auto-selects the closest match and opens it.

```
cl   → opens Claude  (matches "a")
git  → opens GitHub  (matches "g")
```

### Site search

`key` + `space` + `query` searches within that site (for commands that support it).

```
g tailwind css    → github.com/search?q=tailwind+css
y lo-fi beats     → youtube.com/results?search_query=lo-fi+beats
```

### Subcommands

Some commands have subpages under a `/` namespace.

```
a          → claude.ai
a/chatgpt  → chatgpt.com
a/gemini   → gemini.google.com
p          → proton mail
p/drive    → proton drive
p/pass     → proton pass
```

### Direct URLs

Paste or type any URL and press `Enter` — it opens directly. Handles `https://`, bare domains, IPs, and localhost.

```
github.com/anthropics/anthropic-sdk-python
192.168.1.1
localhost:5173
```

### Localhost shortcut

`0` opens `localhost:3000`. Append a port or path to override.

```
0          → localhost:3000
0:5173     → localhost:5173
0:8080/api → localhost:8080/api
```

### Fallback search

Anything that doesn't match a command or URL is searched on DuckDuckGo.

```
best ramen in tokyo   → duckduckgo.com/?q=best+ramen+in+tokyo
```

---

## Keyboard reference

| Key | Action |
|---|---|
| `Enter` | Open — auto-selects best match if no exact command |
| `→` | Accept ghost suggestion (cursor must be at end) |
| `TAB` | Toggle command list |
| `TAB TAB` | Fill best match into input |
| `↑` / `↓` | Browse command history (when list is closed) |
| `↑` / `↓` | Navigate command list rows (when list is open) |
| `Ctrl + L` | Clear terminal output |
| `Ctrl + U` | Wipe current input |
| `ESC` | Close list, or clear input |

---

## Ghost text

As you type, a dimmed suffix appears showing the key-prefix match. It only shows when your input is a prefix of an actual command key — not a name match — so it never misleads.

Accept it with `→` or `TAB TAB`.

---

## Chips

A row of small matched keys appears below the input while you type, with the top match highlighted in blue. Click any chip to fill it.

---

## Customising

Open `startpage.html` in a text editor. All commands live in the `COMMANDS` map near the top of the `<script>` block.

```js
const COMMANDS = new Map([
  ['gh', { name: 'GitHub', url: 'https://github.com', searchTemplate: '/search?q={}' }],
  //      ^key  ^display name  ^destination               ^optional site search pattern
]);
```

Fields:

- `name` — display name shown in the command list
- `url` — destination URL
- `searchTemplate` — optional path appended for `key query` searches; `{}` is replaced with the encoded query
- `suggestions` — optional array of subcommand keys shown as hints (cosmetic only)

Global config at the very top of the script:

```js
const CONFIG = {
  defaultSearch: 'https://duckduckgo.com/?q={}',  // fallback search engine
  newTab: true,                                    // open links in new tab
  chipLimit: 8,                                    // max chips shown while typing
  tabDoubleTapMs: 600,                             // double-TAB window in ms
};
```

---

## Design

- Nord color palette
- JetBrains Mono (falls back to Fira Code, then any monospace)
- Subtle scanline overlay via CSS
- All layout via flexbox, no frameworks
