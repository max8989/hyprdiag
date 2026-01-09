# hyprdiag - Hyprland Diagnostic TUI Tool (Rust)

**Repository Location**: `~/repos/hyprdiag`

A Rust-based terminal interface for monitoring, debugging, and managing Hyprland desktop components with AI-powered troubleshooting.

## Tech Stack
- **Language**: Rust 1.75+ (2024 edition)
- **TUI**: ratatui + crossterm
- **Async Runtime**: tokio
- **AI**: OpenAI API (GPT-4 Turbo) via async-openai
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
│ ──────────────     │  │  ───────────────                                    │
│ [a] Analyze        │  │  1. Update graphics driver: pacman -S mesa          │
│ [c] Copy result    │  │  2. Add render_ahead_of_time = true to hyprland.conf│
│ [d] Clear          │  │  3. Set MESA_LOADER_DRIVER_OVERRIDE=iris            │
│                    │  │                                                     │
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
       │  Terminal   │       │ Print Table │       │ Print Errors │
       └──────┬──────┘       │ Exit        │       │ Exit         │
              │              └─────────────┘       └──────────────┘
       ┌──────▼──────┐
       │ Spawn Tokio │
       │  Runtime    │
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
    │Keyboard│ │ Timer  │ │Channel│       │
    │ Input  │ │ Ticks  │ │ Msgs  │       │
    └────┬───┘ └───┬────┘ └──┬───┘       │
         │         │         │            │
         └─────────┴────┬────┘            │
                        │                 │
                 ┌──────▼──────┐          │
                 │   Update    │          │
                 │    State    │──────────┘
                 └──────┬──────┘
                        │
                 ┌──────▼──────┐
                 │   Render    │
                 │    Frame    │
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
│  │   notify      │  │  │  JSON Parser     │  │  │   Dump Parser       │  │
│  │   Watcher     │  │  │  (async stream)  │  │  │   (on-demand)       │  │
│  └───────┬───────┘  │  └────────┬─────────┘  │  └──────────┬──────────┘  │
│          │          │           │            │             │             │
└──────────┼──────────┴───────────┼────────────┴─────────────┼─────────────┘
           │                      │                          │
           └──────────────────────┼──────────────────────────┘
                                  │
                           ┌──────▼──────┐
                           │  Log Entry  │
                           │   Channel   │
                           │ (mpsc/tokio)│
                           └──────┬──────┘
                                  │
                           ┌──────▼──────┐
                           │  VecDeque   │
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
│                    PARALLEL PROCESSING (tokio::join!)           │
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
                   │ (async)     │
                   └──────┬──────┘
                          │
                   ┌──────▼──────┐
                   │   Parse     │
                   │   JSON      │
                   │  (serde)    │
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
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs                     # Entry point, CLI parsing (clap)
│   ├── lib.rs                      # Library root, re-exports
│   ├── app/
│   │   ├── mod.rs                  # App state, event loop
│   │   ├── state.rs                # Main application state
│   │   ├── events.rs               # Event types and handlers
│   │   └── actions.rs              # Action dispatch
│   ├── ui/
│   │   ├── mod.rs                  # UI module root
│   │   ├── layout.rs               # Main layout rendering
│   │   ├── tabs/
│   │   │   ├── mod.rs
│   │   │   ├── logs.rs             # Log viewer tab
│   │   │   ├── processes.rs        # Process list tab
│   │   │   ├── config.rs           # Config validation tab
│   │   │   └── ai.rs               # AI assist tab
│   │   ├── widgets/
│   │   │   ├── mod.rs
│   │   │   ├── log_viewport.rs     # Scrollable log display
│   │   │   ├── process_table.rs    # Process table widget
│   │   │   ├── filter_panel.rs     # Filter sidebar
│   │   │   └── help_overlay.rs     # Help popup
│   │   └── theme.rs                # Catppuccin Mocha colors
│   ├── services/
│   │   ├── mod.rs
│   │   ├── logs/
│   │   │   ├── mod.rs
│   │   │   ├── watcher.rs          # File watcher (notify crate)
│   │   │   ├── journald.rs         # Journald streaming
│   │   │   └── parser.rs           # Log parsing
│   │   ├── process/
│   │   │   ├── mod.rs
│   │   │   ├── monitor.rs          # Process monitoring (sysinfo)
│   │   │   └── control.rs          # Process control (restart, kill)
│   │   ├── config/
│   │   │   ├── mod.rs
│   │   │   ├── parser.rs           # Hyprland config parser
│   │   │   └── validator.rs        # Validation rules
│   │   ├── ai/
│   │   │   ├── mod.rs
│   │   │   ├── client.rs           # OpenAI client (async-openai)
│   │   │   ├── prompt.rs           # Prompt building
│   │   │   └── response.rs         # Response parsing
│   │   └── docs/
│   │       ├── mod.rs
│   │       ├── fetcher.rs          # Documentation fetcher
│   │       └── cache.rs            # TTL cache
│   ├── models/
│   │   ├── mod.rs
│   │   ├── log_entry.rs            # Log entry struct
│   │   ├── process.rs              # Process info struct
│   │   ├── component.rs            # Hyprland component definition
│   │   └── config_error.rs         # Config validation error
│   └── hyprland/
│       ├── mod.rs
│       ├── ipc.rs                  # Hyprland IPC socket
│       └── commands.rs             # hyprctl commands
├── tests/
│   ├── integration/
│   └── fixtures/
└── config.example.toml
```

## Key Dependencies

```toml
[package]
name = "hyprdiag"
version = "0.1.0"
edition = "2024"
rust-version = "1.75"

[dependencies]
# TUI
ratatui = "0.29"
crossterm = "0.28"

# Async runtime
tokio = { version = "1", features = ["full"] }
tokio-stream = "0.1"

# CLI
clap = { version = "4", features = ["derive"] }

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"
toml = "0.8"

# File watching
notify = "7"

# Process monitoring
sysinfo = "0.32"

# HTTP client for docs & AI
reqwest = { version = "0.12", features = ["json", "rustls-tls"] }

# OpenAI
async-openai = "0.25"

# HTML parsing for docs
scraper = "0.22"

# Regex for log filtering
regex = "1"

# Error handling
thiserror = "2"
anyhow = "1"

# Logging
tracing = "0.1"
tracing-subscriber = "0.3"

# Time
chrono = "0.4"

# Directories
dirs = "5"

[dev-dependencies]
tokio-test = "0.4"
assert_cmd = "2"
predicates = "3"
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
2. Initialize Cargo project with workspace structure
3. Set up clap CLI with `hyprdiag`, `hyprdiag status`, `hyprdiag validate` subcommands
4. Create theme module with Catppuccin Mocha colors using ratatui's Style

### Phase 2: Core TUI
1. Build main App struct with state management
2. Implement terminal setup/teardown with crossterm
3. Create event loop with tokio + crossterm events
4. Build main layout with header (title + tabs) and status bar
5. Add keyboard navigation (1-4 for tabs, j/k for scroll, q to quit)
6. Create help overlay widget (?key)

### Phase 3: Log Viewer
1. Implement file watcher for Hyprland log using notify crate
2. Implement journald streaming via async process (`journalctl --user --follow --output=json`)
3. Create log buffer (VecDeque with 10k max entries)
4. Build log viewport widget with scrolling
5. Add filtering: level checkboxes, source toggles, text/regex filter
6. Use tokio channels (mpsc) for log ingestion

### Phase 4: Process Monitoring
1. Implement process scanner using sysinfo crate
2. Poll every 2 seconds via tokio::time::interval
3. Build process table widget
4. Add quick actions panel: Restart, Kill, Reload Config
5. Implement safe command execution with confirmation for dangerous actions

### Phase 5: Config Validation
1. Build Hyprland config parser (handle sections, source=, variables)
2. Implement validation rules (unknown keys, unbalanced braces, missing files)
3. Add hyprctl integration via Hyprland IPC socket
4. Display errors with file:line references

### Phase 6: AI Integration
1. Add OpenAI client with async-openai, API key from env/config
2. Build context-aware prompt with error logs + component info
3. Parse structured JSON response (summary, cause, recommendations, commands)
4. Display in AI panel with copyable command suggestions
5. **Documentation Fetcher**: Fetch relevant docs from web to enhance AI context:
   - Arch Wiki pages (e.g., `wiki.archlinux.org/title/Hyprland`)
   - Hyprland Wiki (`wiki.hypr.land`)
   - Use scraper crate for HTML parsing
   - Cache with TTL using HashMap + Instant

### Phase 7: Polish
1. Add configuration file (`~/.config/hyprdiag/config.toml`) using dirs crate
2. Implement mouse support via crossterm
3. Add CLI flags (--no-ai, --component=, --level=)
4. Write README with installation and usage
5. Add integration tests with tokio-test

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
poll_interval_ms = 2000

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

```rust
// src/services/docs/fetcher.rs

use std::collections::HashMap;
use std::time::{Duration, Instant};
use anyhow::Result;

pub struct DocsFetcher {
    cache: HashMap<String, CachedDoc>,
    cache_ttl: Duration,
    client: reqwest::Client,
}

pub struct CachedDoc {
    content: String,
    fetched_at: Instant,
}

pub struct DocSnippet {
    pub source: String,
    pub title: String,
    pub content: String,
    pub url: String,
}

// Sources to fetch from
const DOC_SOURCES: &[(&str, &str)] = &[
    ("hyprland", "https://wiki.hypr.land/"),
    ("hyprpaper", "https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper/"),
    ("hyprlock", "https://wiki.hypr.land/Hypr-Ecosystem/hyprlock/"),
    ("waybar", "https://github.com/Alexays/Waybar/wiki"),
    ("arch", "https://wiki.archlinux.org/title/"),
];

impl DocsFetcher {
    pub fn new(cache_ttl: Duration) -> Self {
        Self {
            cache: HashMap::new(),
            cache_ttl,
            client: reqwest::Client::new(),
        }
    }

    pub async fn fetch_relevant_docs(
        &mut self,
        component: &str,
        error_msg: &str,
    ) -> Result<Vec<DocSnippet>> {
        // Implementation
        todo!()
    }

    pub async fn search_arch_wiki(&mut self, query: &str) -> Result<Vec<DocSnippet>> {
        // Implementation
        todo!()
    }
}
```

**AI Workflow with Docs:**
1. User triggers AI analysis on errors
2. Extract keywords from error messages (e.g., "GPU", "rendering", "config")
3. Fetch relevant wiki sections in parallel using tokio::join!
4. Include doc snippets in OpenAI prompt context
5. AI cross-references errors against official docs
6. Recommendations include links to relevant wiki sections

## Core Types

```rust
// src/models/log_entry.rs
use chrono::{DateTime, Local};

#[derive(Debug, Clone)]
pub struct LogEntry {
    pub timestamp: DateTime<Local>,
    pub level: LogLevel,
    pub source: String,
    pub message: String,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum LogLevel {
    Error,
    Warning,
    Info,
    Debug,
}

// src/models/process.rs
use std::time::Duration;

#[derive(Debug, Clone)]
pub struct ProcessInfo {
    pub name: String,
    pub pid: Option<u32>,
    pub status: ProcessStatus,
    pub cpu_percent: f32,
    pub memory_mb: u64,
    pub uptime: Option<Duration>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ProcessStatus {
    Running,
    Stopped,
    Unknown,
}

// src/models/component.rs
#[derive(Debug, Clone)]
pub struct Component {
    pub name: String,
    pub process_name: String,
    pub log_source: LogSource,
    pub config_path: Option<String>,
    pub reload_signal: Option<i32>,
}

#[derive(Debug, Clone)]
pub enum LogSource {
    File(String),
    Journald(String),
}
```

## App State

```rust
// src/app/state.rs
use std::collections::VecDeque;
use crate::models::{LogEntry, ProcessInfo, Component};

pub struct AppState {
    pub active_tab: Tab,
    pub active_panel: usize,

    // Logs tab
    pub logs: VecDeque<LogEntry>,
    pub log_scroll: usize,
    pub log_filters: LogFilters,

    // Process tab
    pub processes: Vec<ProcessInfo>,
    pub selected_process: usize,

    // Config tab
    pub config_files: Vec<ConfigFile>,
    pub validation_results: Vec<ValidationResult>,

    // AI tab
    pub selected_errors: Vec<LogEntry>,
    pub ai_response: Option<AiResponse>,
    pub ai_loading: bool,

    // Global
    pub show_help: bool,
    pub components: Vec<Component>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Tab {
    Logs = 0,
    Processes = 1,
    Config = 2,
    Ai = 3,
}

pub struct LogFilters {
    pub sources: Vec<(String, bool)>,
    pub levels: [bool; 4], // ERR, WRN, INF, DBG
    pub text_filter: String,
    pub use_regex: bool,
}
```

## Next Steps After Implementation

Consider adding:
- **Crash dump viewer** - Parse coredumpctl for Hyprland crashes
- **Config diff** - Compare running config vs file config
- **History** - Track uptime/crashes over time using SQLite
- **Notifications** - Desktop alerts for errors via swaync
- **Export** - Save logs/analysis to file
- **Plugin system** - Allow custom component definitions
