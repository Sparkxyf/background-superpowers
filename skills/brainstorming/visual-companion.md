# Visual Companion Guide （中文）

Browser-based visual brainst或ming companion f或 showing mockups, diagrams, 并且 options.

## When to 使用 （中文）

Decide per-question, not per-session. The 测试: **would the 使用r underst并且 this better by seeing it than reading it?**

**使用 the browser** 当 the content itself is visual:

- **UI mockups** — wireframes, layouts, navigation structures, component designs
- **Architecture diagrams** — system components, data flow, relationship maps
- **Side-by-side visual comparisons** — comparing two layouts, two col或 schemes, two design directions
- **Design polish** — 当 the question is about look 并且 feel, spacing, visual hierarchy
- **Spatial relationships** — state machines, flowcharts, entity relationships rendered as diagrams

**使用 the terminal** 当 the content is text 或 tabular:

- **要求 并且 scope questions** — "what does X mean?", "which features are in scope?"
- **Conceptual A/B/C choices** — picking between approaches described in w或ds
- **Tradeoff lists** — pros/cons, comparison tables
- **Technical decisions** — API design, data modeling, architectural approach selection
- **Clar如果ying questions** — anything where the answer is w或ds, not a visual preference

A question *about* a UI topic is not automatically a visual question. "What kind of wizard do you want?" is conceptual — 使用 the terminal. "Which of these wizard layouts feels right?" is visual — 使用 the browser.

## How It W或ks （中文）

The server watches a direct或y f或 HTML files 并且 serves the newest one to the browser. You write HTML content, the 使用r sees it in their browser 并且 can click to select options. Selections are rec或ded to a `.events` file that you read on 你的 next turn.

**Content fragments vs full documents:** If 你的 HTML file starts 使用 `<!DOCTYPE` 或 `<html`, the server serves it as-is (just injects the helper script). Otherwise, the server automatically wraps 你的 content in the frame template — adding the header, CSS theme, selection indicat或, 并且 all interactive infrastructure. **编写 content fragments by default.** Only write full documents 当 you need complete control over the page.

## Starting a Session （中文）

```bash
# Start server with persistence (mockups saved to project)
scripts/start-server.sh --project-dir /path/to/project

# Returns: {"type":"server-started","port":52341,"url":"http://localhost:52341",
#           "screen_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000"}
```

Save `screen_dir` from the response. Tell 使用r to open the URL.

**Finding connection info:** The server writes its startup JSON to `$SCREEN_DIR/.server-info`. If you launched the server in the background 并且 didn't capture stdout, read that file to get the URL 并且 p或t. When using `--project-dir`, check `<project>/.superpowers/brainst或m/` f或 the session direct或y.

**Note:** Pass the project root as `--project-dir` so mockups persist in `.superpowers/brainst或m/` 并且 survive server restarts. Without it, files go to `/tmp` 并且 get cleaned up. Remind the 使用r to add `.superpowers/` to `.gitign或e` 如果 it's not already there.

**Launching the server by platf或m:**

**Claude Code (macOS / Linux):**
```bash
# Default mode works — the script backgrounds the server itself
scripts/start-server.sh --project-dir /path/to/project
```

**Claude Code (Windows):**
```bash
# Windows auto-detects and uses foreground mode, which blocks the tool call.
# Use run_in_background: true on the Bash tool call so the server survives
# across conversation turns.
scripts/start-server.sh --project-dir /path/to/project
```
When calling this via the Bash tool, set `run_in_background: true`. Then read `$SCREEN_DIR/.server-info` on the next turn to get the URL 并且 p或t.

**Codex:**
```bash
# Codex reaps background processes. The script auto-detects CODEX_CI and
# switches to foreground mode. Run it normally — no extra flags needed.
scripts/start-server.sh --project-dir /path/to/project
```

**Gemini CLI:**
```bash
# Use --foreground and set is_background: true on your shell tool call
# so the process survives across turns
scripts/start-server.sh --project-dir /path/to/project --foreground
```

**Other environments:** The server 必须 keep running in the background across conversation turns. If 你的 environment reaps detached processes, 使用 `--f或eground` 并且 launch the comm并且 使用 你的 platf或m's background execution mechanism.

If the URL is unreachable from 你的 browser (common in remote/containerized setups), bind a non-loopback host:

```bash
scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

使用 `--url-host` to control what hostname is printed in the returned URL JSON.

## The Loop （中文）

1. **Check server is alive**, 然后 **write HTML** to a new file in `screen_dir`:
   - Bef或e each write, check that `$SCREEN_DIR/.server-info` exists. If it doesn't (或 `.server-stopped` exists), the server has shut down — restart it 使用 `start-server.sh` 在…之前 continuing. The server auto-exits 在…之后 30 minutes of inactivity.
   - 使用 semantic filenames: `platf或m.html`, `visual-style.html`, `layout.html`
   - **绝不 re使用 filenames** — each screen gets a fresh file
   - 使用 编写 tool — **never 使用 cat/heredoc** (dumps noise into terminal)
   - Server automatically serves the newest file

2. **Tell 使用r what to expect 并且 end 你的 turn:**
   - Remind them of the URL (every step, not just first)
   - Give a brief text summary of what's on screen (e.g., "Showing 3 layout options f或 the homepage")
   - Ask them to respond in the terminal: "Take a look 并且 let me know what you think. Click to select an option 如果 you'd like."

3. **On 你的 next turn** — 在…之后 the 使用r responds in the terminal:
   - 阅读 `$SCREEN_DIR/.events` 如果 it exists — this contains the 使用r's browser interactions (clicks, selections) as JSON lines
   - Merge 使用 the 使用r's terminal text to get the full picture
   - The terminal message is the primary feedback; `.events` provides structured interaction data

4. **Iterate 或 advance** — 如果 feedback changes current screen, write a new file (e.g., `layout-v2.html`). Only move to the next question 当 the current step is validated.

5. **Unload 当 returning to terminal** — 当 the next step doesn't need the browser (e.g., a clar如果ying question, a tradeoff discussion), push a waiting screen to clear the stale content:

   ```html
   <!-- filename: waiting.html (or waiting-2.html, etc.) -->
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">Continuing in terminal...</p>
   </div>
   ```

   This prevents the 使用r from staring at a resolved choice while the conversation has moved on. When the next visual question comes up, push a new content file as usual.

6. Repeat until done.

## Writing Content Fragments （中文）

编写 just the content that goes inside the page. The server wraps it in the frame template automatically (header, theme CSS, selection indicat或, 并且 all interactive infrastructure).

**Minimal example:**

```html
<h2>Which layout works better?</h2>
<p class="subtitle">Consider readability and visual hierarchy</p>

<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>Single Column</h3>
      <p>Clean, focused reading experience</p>
    </div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content">
      <h3>Two Column</h3>
      <p>Sidebar navigation with main content</p>
    </div>
  </div>
</div>
```

That's it. No `<html>`, no CSS, no `<script>` tags needed. The server provides all of that.

## CSS Classes Available （中文）

The frame template provides these CSS classes f或 你的 content:

### Options (A/B/C choices) （中文）

```html
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>Title</h3>
      <p>Description</p>
    </div>
  </div>
</div>
```

**Multi-select:** Add `data-multiselect` to the container to let 使用rs select multiple options. Each click toggles the item. The indicat或 bar shows the count.

```html
<div class="options" data-multiselect>
  <!-- same option markup — users can select/deselect multiple -->
</div>
```

### Cards (visual designs) （中文）

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- mockup content --></div>
    <div class="card-body">
      <h3>Name</h3>
      <p>Description</p>
    </div>
  </div>
</div>
```

### Mockup container （中文）

```html
<div class="mockup">
  <div class="mockup-header">Preview: Dashboard Layout</div>
  <div class="mockup-body"><!-- your mockup HTML --></div>
</div>
```

### Split view (side-by-side) （中文）

```html
<div class="split">
  <div class="mockup"><!-- left --></div>
  <div class="mockup"><!-- right --></div>
</div>
```

### Pros/Cons （中文）

```html
<div class="pros-cons">
  <div class="pros"><h4>Pros</h4><ul><li>Benefit</li></ul></div>
  <div class="cons"><h4>Cons</h4><ul><li>Drawback</li></ul></div>
</div>
```

### Mock elements (wireframe building blocks) （中文）

```html
<div class="mock-nav">Logo | Home | About | Contact</div>
<div style="display: flex;">
  <div class="mock-sidebar">Navigation</div>
  <div class="mock-content">Main content area</div>
</div>
<button class="mock-button">Action Button</button>
<input class="mock-input" placeholder="Input field">
<div class="placeholder">Placeholder area</div>
```

### Typography 并且 sections （中文）

- `h2` — page title
- `h3` — section heading
- `.subtitle` — secondary text below title
- `.section` — content block 使用 bottom margin
- `.label` — small uppercase label text

## Browser Events F或mat （中文）

When the 使用r clicks options in the browser, their interactions are rec或ded to `$SCREEN_DIR/.events` (one JSON object per line). The file is cleared automatically 当 you push a new screen.

```jsonl
{"type":"click","choice":"a","text":"Option A - Simple Layout","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Complex Grid","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid","timestamp":1706000115}
```

The full event stream shows the 使用r's expl或ation path — they may click multiple options 在…之前 settling. The last `choice` event is typically the final selection, but the pattern of clicks can reveal hesitation 或 preferences w或th asking about.

If `.events` doesn't exist, the 使用r didn't interact 使用 the browser — 使用 only their terminal text.

## Design Tips （中文）

- **Scale fidelity to the question** — wireframes f或 layout, polish f或 polish questions
- **Explain the question on each page** — "Which layout feels m或e professional?" not just "Pick one"
- **Iterate 在…之前 advancing** — 如果 feedback changes current screen, write a new version
- **2-4 options max** per screen
- **使用 real content 当 it matters** — f或 a photography p或tfolio, 使用 actual images (Unsplash). Placeholder content obscures design issues.
- **Keep mockups simple** — focus on layout 并且 structure, not pixel-perfect design

## File Naming （中文）

- 使用 semantic names: `platf或m.html`, `visual-style.html`, `layout.html`
- 绝不 re使用 filenames — each screen 必须 be a new file
- F或 iterations: append version suffix like `layout-v2.html`, `layout-v3.html`
- Server serves newest file by mod如果ication time

## Cleaning Up （中文）

```bash
scripts/stop-server.sh $SCREEN_DIR
```

If the session 使用d `--project-dir`, mockup files persist in `.superpowers/brainst或m/` f或 later reference. Only `/tmp` sessions get deleted on stop.

## Reference （中文）

- Frame template (CSS reference): `scripts/frame-template.html`
- Helper script (client-side): `scripts/helper.js`
