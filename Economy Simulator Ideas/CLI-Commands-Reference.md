# CLI Commands Reference

Quick reference for `econ-*` workflow automation commands.

## Quick Start

```bash
# First time setup: add to PATH
source ~/.zshrc

# Basic workflow
econ-status              # See where you are
econ-context            # Copy context for AI (auto-clipboard)
econ-park "idea here"   # Quick-capture stray ideas
```

---

## Commands

### `econ-status`
**Shows dashboard of current state**

```bash
econ-status
```

Displays:
- Current focus
- Recent parking lot items (Hot section)
- Last session summary

Use this to quickly orient yourself when starting work.

---

### `econ-context`
**Copy Context Bridge to clipboard**

```bash
econ-context
```

- Reads `00-Context-Bridge.md`
- Automatically copies to clipboard (macOS pbcopy)
- Displays the content in terminal

Use this at the start of any AI session (ChatGPT, Claude, Gemini) to give them full context.

---

### `econ-focus "topic"`
**Set your current focus**

```bash
econ-focus "Core market settlement mechanisms"
econ-focus "Labor market modeling"
```

- Updates `00-Context-Bridge.md` with your ONE current focus
- Enforces single-tasking mindset
- Previous focus gets archived (timestamps added)

Use when switching to a new area of work.

---

### `econ-park "idea"`
**Quick-capture ideas to Parking Lot**

```bash
econ-park "What about modeling derivatives?"
econ-park "Should we add seasonal effects to production?"
```

- Appends to `04-Parking-Lot.md` under "Hot" section
- Adds timestamp automatically
- Takes 2 seconds - minimal friction

ADHD-friendly: capture and continue without losing focus.

---

### `econ-update "summary"`
**Save session summary after AI work**

```bash
econ-update "Designed price settlement using Evans model"
econ-update "Brainstormed labor market heterogeneity approaches with ChatGPT"
```

- Updates `00-Context-Bridge.md` "Last Session Summary"
- Adds timestamp
- Keeps only last 3 summaries (prevents bloat)

Use at the end of each AI session to maintain continuity.

---

### `econ-brainstorm "topic"`
**Create new brainstorm session file**

```bash
econ-brainstorm "Capital markets financing"
econ-brainstorm "Government policy mechanisms"
```

- Creates `03-Brainstorms/YYYY-MM-DD-topic.md` from template
- Auto-opens in `$EDITOR` (or VS Code/default app)
- Template includes: Prompt, Ideas, Insights sections

Best for: Rapid ideation sessions with ChatGPT.

---

### `econ-design "component"`
**Create new design session file**

```bash
econ-design "Price Settlement Module"
econ-design "Labor Market System"
```

- Creates `02-Design/Core/component.md` from template
- Auto-opens in `$EDITOR` (or VS Code/default app)
- Template includes: Focus, Constraints, Decision, Rationale

Best for: Structured design work with Claude.

---

## Typical Workflows

### Starting a Session with AI
```bash
econ-status           # Check current state
econ-context         # Copy to clipboard
# Paste into ChatGPT/Claude/Gemini
```

### Capturing a Tangent Idea
```bash
# Mid-conversation, idea hits:
econ-park "multi-period capital depreciation model"
# Immediately return to current focus
```

### Ending an AI Session
```bash
econ-update "Finalized consumer utility function approach - using CES over Cobb-Douglas"
```

### Switching Focus Areas
```bash
econ-focus "Government tax policy system"
econ-design "Tax Policy"  # Opens new design doc
```

---

## File Structure

Commands operate on this structure:
```
Economy Simulator Ideas/
├── 00-Context-Bridge.md      # Modified by: focus, update, context
├── 01-Active/                # Not used by scripts (manual)
├── 02-Design/
│   ├── Core/                 # Modified by: econ-design
│   └── Extensions/
├── 03-Brainstorms/           # Modified by: econ-brainstorm
├── 04-Parking-Lot.md         # Modified by: econ-park
└── 05-Archive/               # Manual archiving
```

---

## Configuration

All scripts use `ECON_PROJECT` environment variable:

```bash
# Default location (auto-set)
ECON_PROJECT="/Users/teegingroves/Programming/Economy Simulator/Economy Simulator Ideas"

# Override if you move the project:
export ECON_PROJECT="/path/to/new/location"
```

---

## Troubleshooting

**"Command not found"**
```bash
source ~/.zshrc  # Reload PATH
```

**Scripts not executable**
```bash
chmod +x ~/.local/bin/econ-*
```

**Context Bridge not found**
```bash
# Check ECON_PROJECT path
echo $ECON_PROJECT
```

---

*Scripts located in: `~/.local/bin/econ-*`*
