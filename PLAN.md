# hyprdiag - Hyprland Diagnostic TUI Tool

**Repository Location**: `~/repos/hyprdiag`

A Go-based terminal interface for monitoring, debugging, and managing Hyprland desktop components with AI-powered troubleshooting.

## Tech Stack
- **Language**: Go 1.22+
- **TUI**: bubbletea + lipgloss + bubbles (Charm stack)
- **AI**: OpenAI API (GPT-4 Turbo)
- **Theme**: Catppuccin Mocha (matching your existing setup)

## Features

| Tab | Feature | Description |
|-----|---------|-------------|
| 1 | **Live Logs** | Stream logs from Hyprland, journald; filter by level/source/regex |
| 2 | **Processes** | Status, CPU/memory, uptime for each component |
| 3 | **Config** | Validate Hyprland configs, show syntax errors |
| 4 | **AI Assist** | Send errors to OpenAI for troubleshooting recommendations |

**Quick Actions**: Restart, kill, reload config for any component from the TUI.

---

## UI Layout & Navigation

### Main Screen Layout
```
┌─────────────────────────────────────────────────────────────────────────────┐
│  hyprdiag v0.1.0                      [1]Logs  [2]Procs  [3]Config  [4]AI   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                            CONTENT AREA                                     │
│                     (Changes based on active tab)                           │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│ q:Quit  1-4:Tab  Tab:Panel  j/k:Scroll  /:Filter  r:Restart  ?:Help         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tab 1: Logs View
```
┌─ Sources ──────────┐  ┌─ Live Logs ─────────────────────────────────────────┐
│ [x] Hyprland       │  │ 12:34:56 [ERR] hyprland   GPU render timeout        │
│ [x] waybar         │  │ 12:34:55 [WRN] waybar     module 'cpu' slow         │
│ [x] hypridle       │  │ 12:34:54 [INF] hyprpaper  wallpaper loaded          │
│ [ ] hyprpaper      │  │ 12:34:53 [INF] swaync     notification shown        │
│ [ ] hyprlock       │  │ 12:34:52 [DBG] hyprland   window focus changed      │
│ [ ] swaync         │  │ ...                                                 │
│ [ ] swayosd        │  │                                                     │
│ [ ] wlogout        │  │                                                     │
├────────────────────┤  │                                                     │
│ Level Filter:      │  │                                                     │
│ [x] ERR  [x] WRN   │  │                                                     │
│ [x] INF  [ ] DBG   │  │                                                     │
├────────────────────┤  │                                                     │
│ Text: [________]   │  │                                                     │
│ [ ] Regex          │  └─────────────────────────────────────────────────────┘
└────────────────────┘
      Panel 1                              Panel 2 (scrollable)
```

### Tab 2: Processes View
```
┌─ Processes ─────────────────────────────────────────────────────────────────┐
│ NAME           STATUS     PID      CPU     MEM      UPTIME                  │
│─────────────────────────────────────────────────────────────────────────────│
│ ▸ Hyprland     ● Running  1234     2.1%    156MB    2h 34m                  │
│   waybar       ● Running  1235     0.5%    45MB     2h 34m                  │
│   hyprpaper    ● Running  1236     0.0%    12MB     2h 34m                  │
│   hypridle     ● Running  1237     0.0%    8MB      2h 34m                  │
│   swaync       ● Running  1238     0.1%    23MB     2h 34m                  │
│   swayosd      ○ Stopped  -        -       -        -                       │
│   hyprlock     ○ Stopped  -        -       -        -                       │
│   wlogout      ○ Stopped  -        -       -        -                       │
└─────────────────────────────────────────────────────────────────────────────┘
┌─ Actions (for selected) ────────────────────────────────────────────────────┐
│  [r] Restart    [K] Kill    [R] Reload Config    [l] View Logs    [c] Config │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Tab 3: Config View
```
┌─ Config Files ─────┐  ┌─ Validation Results ────────────────────────────────┐
│ ▸ hyprland.conf    │  │                                                     │
│   keybindings.conf │  │  ✓ hyprland.conf - OK                               │
│   hypridle.conf    │  │  ✓ keybindings.conf - OK                            │
│   hyprpaper.conf   │  │  ✗ hypridle.conf - 2 errors                         │
│   hyprlock.conf    │  │      Line 12: Unknown key 'timout' (did you mean    │
│   waybar/config    │  │               'timeout'?)                           │
│   waybar/style.css │  │      Line 45: Unbalanced braces                     │
│                    │  │  ✓ hyprpaper.conf - OK                              │
│                    │  │  ⚠ hyprlock.conf - 1 warning                        │
│                    │  │      Line 8: sourced file not found:                │
│ [V] Validate All   │  │               ~/.config/hypr/colors.conf            │
│ [R] Reload Hyprland│  │                                                     │
└────────────────────┘  └─────────────────────────────────────────────────────┘
```

### Tab 4: AI Assist View
```
┌─ Error Selection ──┐  ┌─ AI Analysis ───────────────────────────────────────┐
│                    │  │                                                     │
│ Select errors to   │  │  Summary                                            │
│ analyze:           │  │  ────────                                           │
│                    │  │  GPU render timeouts indicate the graphics driver   │
│ [x] GPU render     │  │  is struggling with Hyprland's rendering pipeline.  │
│     timeout (3)    │  │                                                     │
│ [ ] waybar module  │  │  Probable Cause                                     │
│     slow (1)       │  │  ──────────────                                     │
│ [ ] config parse   │  │  Intel i915 driver known issue with Hyprland on     │
│     error (1)      │  │  kernel 6.12. See: wiki.archlinux.org/title/Intel   │
│                    │  │                                                     │
│                    │  │  Recommendations                                    │
│                    │  │  ───────────────                                    │
│ ──────────────     │  │  1. Update graphics driver: pacman -S mesa          │
│ [a] Analyze        │  │  2. Add render_ahead_of_time = true to hyprland.conf│
│ [c] Copy result    │  │  3. Set MESA_LOADER_DRIVER_OVERRIDE=iris            │
│ [d] Clear          │  │                                                     │
│                    │  │  Suggested Commands                                 │
│                    │  │  ──────────────────                                 │
│                    │  │  ┌────────────────────────────────────────────────┐ │
│                    │  │  │ sudo pacman -Syu mesa vulkan-intel             │ │
│                    │  │  └────────────────────────────────────────────────┘ │
└────────────────────┘  └─────────────────────────────────────────────────────┘
```

---

## Program Flow Charts

### Main Application Flow
```
                              ┌─────────────┐
                              │   Start     │
                              └──────┬──────┘
                                     │
                              ┌──────▼──────┐
                              │ Parse CLI   │
                              │   Args      │
                              └──────┬──────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
       ┌──────▼──────┐       ┌──────▼──────┐       ┌──────▼──────┐
       │  hyprdiag   │       │  hyprdiag   │       │  hyprdiag   │
       │  (TUI)      │       │   status    │       │  validate   │
       └──────┬──────┘       └──────┬──────┘       └──────┬──────┘
              │                     │                     │
       ┌──────▼──────┐       ┌──────▼──────┐       ┌──────▼──────┐
       │ Initialize  │       │ Scan Procs  │       │ Parse Configs│
       │ Bubbletea   │       │ Print Table │       │ Print Errors │
       └──────┬──────┘       │ Exit        │       │ Exit         │
              │              └─────────────┘       └──────────────┘
       ┌──────▼──────┐
       │ Start       │
       │ Services    │
       └──────┬──────┘
              │
    ┌─────────┼─────────┬─────────────┐
    │         │         │             │
┌───▼───┐ ┌───▼───┐ ┌───▼───┐   ┌─────▼─────┐
│ Log   │ │Process│ │Config │   │   Docs    │
│Watcher│ │Monitor│ │Loader │   │  Fetcher  │
└───┬───┘ └───┬───┘ └───┬───┘   └─────┬─────┘
    │         │         │             │
    └─────────┴────┬────┴─────────────┘
                   │
            ┌──────▼──────┐
            │   Main      │
            │   Event     │◄──────────────┐
            │   Loop      │               │
            └──────┬──────┘               │
                   │                      │
         ┌─────────┼─────────┐            │
         │         │         │            │
    ┌────▼───┐ ┌───▼────┐ ┌──▼───┐       │
    │Keyboard│ │ Timer  │ │ Data │       │
    │ Input  │ │ Ticks  │ │ Msgs │       │
    └────┬───┘ └───┬────┘ └──┬───┘       │
         │         │         │            │
         └─────────┴────┬────┘            │
                        │                 │
                 ┌──────▼──────┐          │
                 │   Update    │          │
                 │   Model     │──────────┘
                 └──────┬──────┘
                        │
                 ┌──────▼──────┐
                 │   Render    │
                 │    View     │
                 └─────────────┘
```

### Log Streaming Flow
```
┌──────────────────────────────────────────────────────────────────────────┐
│                           LOG SOURCES                                    │
├─────────────────────┬────────────────────────┬───────────────────────────┤
│                     │                        │                           │
│  ┌───────────────┐  │  ┌──────────────────┐  │  ┌─────────────────────┐  │
│  │ Hyprland Log  │  │  │    journalctl    │  │  │   Coredumpctl       │  │
│  │    File       │  │  │   --user --follow│  │  │   (crash dumps)     │  │
│  └───────┬───────┘  │  └────────┬─────────┘  │  └──────────┬──────────┘  │
│          │          │           │            │             │             │
│  ┌───────▼───────┐  │  ┌────────▼─────────┐  │  ┌──────────▼──────────┐  │
│  │   fsnotify    │  │  │  JSON Parser     │  │  │   Dump Parser       │  │
│  │   Watcher     │  │  │  (stream)        │  │  │   (on-demand)       │  │
│  └───────┬───────┘  │  └────────┬─────────┘  │  └──────────┬──────────┘  │
│          │          │           │            │             │             │
└──────────┼──────────┴───────────┼────────────┴─────────────┼─────────────┘
           │                      │                          │
           └──────────────────────┼──────────────────────────┘
                                  │
                           ┌──────▼──────┐
                           │  Log Entry  │
                           │   Channel   │
                           │  (buffered) │
                           └──────┬──────┘
                                  │
                           ┌──────▼──────┐
                           │  Ring Buffer│
                           │  (10k max)  │
                           └──────┬──────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
             ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
             │   Level     │ │  Source │ │    Text     │
             │   Filter    │ │  Filter │ │   Filter    │
             └──────┬──────┘ └────┬────┘ └──────┬──────┘
                    │             │             │
                    └─────────────┼─────────────┘
                                  │
                           ┌──────▼──────┐
                           │  Log Viewer │
                           │  Viewport   │
                           └─────────────┘
```

### AI Analysis Flow
```
┌─────────────┐
│ User Selects│
│ Errors      │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PARALLEL PROCESSING                          │
├─────────────────────┬───────────────────────────────────────────┤
│                     │                                           │
│  ┌───────────────┐  │  ┌─────────────────────────────────────┐  │
│  │ Extract       │  │  │        Fetch Documentation          │  │
│  │ Keywords      │  │  ├─────────────────────────────────────┤  │
│  │               │  │  │  ┌──────────┐  ┌──────────────────┐ │  │
│  │ "GPU"         │  │  │  │ Hyprland │  │    Arch Wiki     │ │  │
│  │ "render"      │  │  │  │   Wiki   │  │                  │ │  │
│  │ "timeout"     │  │  │  └────┬─────┘  └────────┬─────────┘ │  │
│  │               │  │  │       │                 │           │  │
│  └───────┬───────┘  │  │       └────────┬────────┘           │  │
│          │          │  │                │                    │  │
│          │          │  │         ┌──────▼──────┐             │  │
│          │          │  │         │   Cache     │             │  │
│          │          │  │         │   (1hr TTL) │             │  │
│          │          │  │         └──────┬──────┘             │  │
│          │          │  │                │                    │  │
└──────────┼──────────┴──┴────────────────┼────────────────────┘
           │                              │
           └──────────────┬───────────────┘
                          │
                   ┌──────▼──────┐
                   │   Build     │
                   │   Prompt    │
                   │ ┌─────────┐ │
                   │ │ Errors  │ │
                   │ │ Context │ │
                   │ │ Docs    │ │
                   │ └─────────┘ │
                   └──────┬──────┘
                          │
                   ┌──────▼──────┐
                   │   OpenAI    │
                   │   API Call  │
                   │ (GPT-4)     │
                   └──────┬──────┘
                          │
                   ┌──────▼──────┐
                   │   Parse     │
                   │   JSON      │
                   │  Response   │
                   └──────┬──────┘
                          │
            ┌─────────────┼─────────────┐
            │             │             │
     ┌──────▼───┐  ┌──────▼───┐  ┌──────▼──────┐
     │ Summary  │  │ Causes   │  │ Recommend-  │
     │          │  │          │  │ ations +    │
     │          │  │          │  │ Commands    │
     └──────────┘  └──────────┘  └─────────────┘
```

### Navigation State Machine
```
                         ┌─────────────────────────────────────┐
                         │                                     │
         ┌───────────────┼───────────────┬─────────────────┐   │
         │               │               │                 │   │
         ▼               ▼               ▼                 ▼   │
    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
    │  LOGS   │◄──►│ PROCESS │◄──►│ CONFIG  │◄──►│   AI    │  │
    │  Tab 1  │    │  Tab 2  │    │  Tab 3  │    │  Tab 4  │  │
    └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘  │
         │              │              │              │        │
    Keys: 1        Keys: 2        Keys: 3        Keys: 4      │
         │              │              │              │        │
         ▼              ▼              ▼              ▼        │
    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
    │ Sources │    │ Process │    │ Files   │    │ Errors  │  │
    │ Panel   │◄──►│  Table  │◄──►│  List   │◄──►│  List   │  │
    │         │Tab │         │Tab │         │Tab │         │  │
    └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘  │
         │              │              │              │        │
         │ Tab          │ Enter        │ Tab          │ a      │
         ▼              ▼              ▼              ▼        │
    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
    │  Logs   │    │ Actions │    │ Details │    │ Results │  │
    │ Viewport│    │  Panel  │    │  Panel  │    │  Panel  │  │
    └─────────┘    └─────────┘    └─────────┘    └─────────┘  │
                                                              │
    ┌─────────────────────────────────────────────────────────┘
    │  Global Keys:
    │  q     → Quit
    │  ?     → Help overlay (toggle)
    │  /     → Filter mode (in logs)
    │  Esc   → Exit filter/close overlay
    └──────────────────────────────────────────────────
```

---

## Project Structure

```
hyprdiag/
├── main.go                          # CLI entry point (cobra)
├── internal/
│   ├── app/                         # Main bubbletea model, keys, messages
│   ├── components/                  # TUI components
│   │   ├── logviewer/               # Log viewport with filtering
│   │   ├── processlist/             # Process table with actions
│   │   ├── configview/              # Config validation display
│   │   └── aiassist/                # AI recommendations panel
│   ├── models/                      # Data models (process, log, component)
│   ├── services/
│   │   ├── logs/                    # Log watchers (file, journald)
│   │   ├── process/                 # Monitor + control (gopsutil)
│   │   ├── config/                  # Hyprland config parser
│   │   ├── ai/                      # OpenAI integration
│   │   └── docs/                    # Documentation fetcher (Arch Wiki, Hyprland Wiki)
│   └── styles/                      # Lipgloss Catppuccin theme
└── pkg/hyprland/                    # Hyprland IPC utilities
```

## Key Dependencies

```go
github.com/charmbracelet/bubbletea   // TUI framework
github.com/charmbracelet/bubbles     // Components (viewport, table, spinner)
github.com/charmbracelet/lipgloss    // Styling
github.com/fsnotify/fsnotify         // File watching for logs
github.com/shirou/gopsutil/v3        // CPU/memory monitoring
github.com/sashabaranov/go-openai    // OpenAI API
github.com/spf13/cobra               // CLI
github.com/PuerkitoBio/goquery       // HTML parsing for docs fetching
github.com/gocolly/colly/v2          // Web scraping for Arch/Hyprland wikis
```

## Monitored Components

Based on your `exec-once` in hyprland.conf:
- **hyprland** - Logs at `$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/hyprland.log`
- **hyprpaper** - journalctl --user
- **waybar** - journalctl --user, reload via `killall -SIGUSR2 waybar`
- **hypridle** - journalctl --user
- **hyprlock** - journalctl --user
- **swaync** - journalctl --user
- **swayosd-server** - journalctl --user
- **wlogout** - journalctl --user

## Implementation Plan

### Phase 1: Project Setup
1. Create new repo `hyprdiag`
2. Initialize Go module with dependencies
3. Set up cobra CLI with `hyprdiag`, `hyprdiag status`, `hyprdiag validate` commands
4. Create lipgloss styles using Catppuccin Mocha colors

### Phase 2: Core TUI
1. Build main app model with 4-tab layout
2. Implement header (title + tabs) and status bar
3. Add keyboard navigation (1-4 for tabs, j/k for scroll, q to quit)
4. Create help overlay (?key)

### Phase 3: Log Viewer
1. Implement file watcher for Hyprland log using fsnotify
2. Implement journald streaming via `journalctl --user --follow --output=json`
3. Create log buffer (ring buffer, 10k entries)
4. Build log viewer component with viewport
5. Add filtering: level checkboxes, source toggles, text/regex filter

### Phase 4: Process Monitoring
1. Implement process scanner using gopsutil
2. Poll every 2 seconds for status/CPU/memory
3. Build process table component
4. Add quick actions panel: Restart, Kill, Reload Config
5. Implement safe command execution with confirmation for dangerous actions

### Phase 5: Config Validation
1. Build Hyprland config parser (handle sections, source=, variables)
2. Implement validation rules (unknown keys, unbalanced braces, missing files)
3. Add hyprctl integration for live validation
4. Display errors with file:line references

### Phase 6: AI Integration
1. Add OpenAI client with API key from env/config
2. Build context-aware prompt with error logs + component info
3. Parse structured JSON response (summary, cause, recommendations, commands)
4. Display in AI panel with copyable command suggestions
5. **Documentation Fetcher**: Fetch relevant docs from web to enhance AI context:
   - Arch Wiki pages (e.g., `wiki.archlinux.org/title/Hyprland`)
   - Hyprland Wiki (`wiki.hypr.land`)
   - Package man pages via web
   - Use docs to validate AI recommendations before showing to user

### Phase 7: Polish
1. Add configuration file (`~/.config/hyprdiag/config.toml`)
2. Implement mouse support
3. Add CLI flags (--no-ai, --component=, --level=)
4. Write README with installation and usage

## Key Keybindings

| Key | Action |
|-----|--------|
| 1-4 | Switch tabs |
| j/k | Scroll up/down |
| Tab | Next panel |
| / | Filter logs |
| r | Restart selected process |
| K | Kill selected process |
| R | Reload config |
| a | Analyze with AI |
| ? | Help |
| q | Quit |

## Configuration

```toml
# ~/.config/hyprdiag/config.toml
[openai]
api_key = "sk-..."  # or use OPENAI_API_KEY env var
model = "gpt-4-turbo-preview"

[logging]
buffer_size = 10000
poll_interval = "2s"

[components]
# Override default component definitions if needed
```

## CLI Usage

```bash
# Launch TUI
hyprdiag

# Print component status and exit
hyprdiag status

# Validate config files
hyprdiag validate

# Filter to specific component
hyprdiag --component=waybar
```

## Documentation Fetcher Service

The `docs` service fetches and caches documentation to enhance AI recommendations:

```go
// internal/services/docs/fetcher.go
type DocsFetcher struct {
    cache    map[string]CachedDoc
    cacheTTL time.Duration
}

// Sources to fetch from
var docSources = map[string]string{
    "hyprland":  "https://wiki.hypr.land/",
    "hyprpaper": "https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper/",
    "hyprlock":  "https://wiki.hypr.land/Hypr-Ecosystem/hyprlock/",
    "waybar":    "https://github.com/Alexays/Waybar/wiki",
    "arch":      "https://wiki.archlinux.org/title/",
}

func (f *DocsFetcher) FetchRelevantDocs(component string, errorMsg string) ([]DocSnippet, error)
func (f *DocsFetcher) SearchArchWiki(query string) ([]DocSnippet, error)
```

**AI Workflow with Docs:**
1. User triggers AI analysis on errors
2. Extract keywords from error messages (e.g., "GPU", "rendering", "config")
3. Fetch relevant wiki sections in parallel
4. Include doc snippets in OpenAI prompt context
5. AI cross-references errors against official docs
6. Recommendations include links to relevant wiki sections

## Next Steps After Implementation

Consider adding:
- **Crash dump viewer** - Parse coredumpctl for Hyprland crashes
- **Config diff** - Compare running config vs file config
- **History** - Track uptime/crashes over time
- **Notifications** - Desktop alerts for errors via swaync
- **Export** - Save logs/analysis to file
