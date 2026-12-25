# kUML Diagrams — Obsidian Plugin

Render [kUML](https://kuml.dev) diagram scripts as inline SVG in your Obsidian notes.  
Supports every notation the kUML CLI renders — UML 2, SysML 2, C4, BPMN 2.0, ERM and Service Blueprint — with syntax highlighting in the editor.

**Project:** [kuml.dev](https://kuml.dev) · [Handbook](https://docs.kuml.dev) · [Source](https://github.com/kuml-dev/kUML)

## What it looks like

Write a fenced code block tagged `kuml`:

~~~markdown
```kuml
classDiagram(name = "Order Domain") {
    val customer = classOf(name = "Customer") {
        attribute(name = "name", type = "String")
        attribute(name = "email", type = "String")
    }
    val order = classOf(name = "Order") {
        attribute(name = "id", type = "String")
        attribute(name = "status", type = "String")
    }
    association(source = customer, target = order) {
        source { multiplicity(spec = "1") }
        target { multiplicity(spec = "0..*"); role = "orders" }
    }
}
```
~~~

No imports are needed; the kUML scripting host provides them.  
In Reading View the block renders as an inline SVG diagram. Click a diagram to open a zoom view with pan, fit and SVG or PNG download.  
In Source Mode and Live Preview the DSL keywords, strings, and comments are syntax-highlighted.

## Installation

The plugin is not listed in the Obsidian community plugin directory yet, so it cannot be found under **Settings → Community Plugins → Browse**. Install it with BRAT or by hand.

### BRAT or manual

1. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat)
2. Add `kuml-dev/obsidian-kuml` as a beta plugin

Or download `main.js`, `manifest.json`, `styles.css` from the [latest release](https://github.com/kuml-dev/obsidian-kuml/releases/latest) and place them in `.obsidian/plugins/kuml/` (the plugin id is `kuml`).

## Prerequisites

The plugin renders via either:

| Mode | Requirement |
|---|---|
| **Server** (tried first in Auto mode) | kUML server running on the configured URL: `kuml serve --port 4242` (`kuml serve` alone listens on port 8080) |
| **CLI** (desktop fallback) | kUML CLI installed: `brew install kuml-dev/kuml/kuml` or see the [Quickstart](https://kuml.dev/quickstart) for all install options |

## Setup

After enabling the plugin, open **Settings → kUML Diagrams**:

| Setting | Default | Description |
|---|---|---|
| Render mode | Auto | Auto = try Server, fall back to CLI |
| Server URL | `http://localhost:4242` | URL of a running `kuml serve` instance |
| CLI path | `kuml` | Path to the `kuml` binary |
| Show kUML watermark | off | Adds a small "Powered by kUML" label to rendered diagrams |

**Quick start with server mode:**

```bash
# Install kUML CLI
brew install kuml-dev/kuml/kuml   # macOS
sdk install kuml                  # SDKMAN!

# Start the server on the port the plugin expects (runs until you stop it)
kuml serve --port 4242
```

Then open or refresh your vault — diagrams render automatically.

## Usage

Any fenced code block tagged `` ```kuml `` is processed:

- **Reading View**: rendered as inline SVG
- **Source Mode / Live Preview**: syntax-highlighted DSL

A block tagged `` ```kuml-animated `` renders a SMIL-animated SVG of a state machine or activity. This needs the CLI and works on desktop only. An optional first line `// trace: <vault-relative path>` names a recorded trace file to play back.

### Supported diagram types

The plugin passes the script to kUML unchanged, so every diagram the installed kUML version renders works here.

| Notation | DSL entry point |
|---|---|
| UML class | `classDiagram(name = "…") { … }` |
| UML state machine | `stateDiagram(name = "…") { … }` |
| UML sequence | `sequenceDiagram(name = "…") { … }` |
| UML use case | `useCaseDiagram(name = "…") { … }` |
| UML activity | `activityDiagram(name = "…") { … }` |
| Other UML diagrams | all 14 UML diagram types, e.g. `componentDiagram`, `deploymentDiagram`, `timingDiagram` |
| C4 | `c4Model { … }` — six diagram types (system landscape, system context, container, component, dynamic, deployment) |
| SysML 2 | `sysml2Model { … }` — all 9 diagram types (BDD, IBD, PAR, REQ, ACT, SEQ, STM, UC, PKG) |
| BPMN 2.0 | `bpmnModel { … }` |
| ERM | `ermModel { … }` |
| Service Blueprint | `blueprint { … }` |

Full DSL reference: [docs.kuml.dev](https://docs.kuml.dev)

## Troubleshooting

**"kUML render error: fetch failed"**  
→ The server is not running. Start with `kuml serve`, or switch Render mode to **CLI** in Settings.

**"kUML render error: spawn kuml ENOENT"**  
→ CLI not found. Install kUML and check the CLI Path in Settings.

**Diagram shows but looks broken (missing nodes/edges)**  
→ Check the kUML version: `kuml --version` and update to the current release. `kuml-animated` blocks need kUML 0.20.1 or later, the watermark setting 0.38.0 or later; newer diagram types need the release that introduced them. The plugin was last checked against kUML 0.60.0.

**Syntax highlighting not active**  
→ Reload Obsidian after enabling the plugin.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
