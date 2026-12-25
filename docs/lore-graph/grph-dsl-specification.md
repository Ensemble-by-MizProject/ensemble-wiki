[Home](../../README.md) / [Lore Graph](README.md) / `.grph` DSL Specification

# `.grph` DSL Specification (V1)

| Field | Value |
|---|---|
| Audience | Tooling authors, AI agents, power users editing raw `.grph` graphs |
| Source Crates | `ensemble-core` (`crates/ensemble-core/src/lore_graph.rs`) |
| Applies To | `lore/graphs/data.grph` and named `lore/graphs/<name>.grph` files |

The `.grph` format is Ensemble's compact visual story-graph language. On disk inside `.ao3proj` or `.eff` archives, every `.grph` file consists of an 8-byte binary magic header followed immediately by UTF-8 DSL text.

---

## Binary Magic Header

```text
GRPH_MAGIC_BYTES = [0x89, b'G', b'R', b'P', b'H', 0x01, b'\r', b'\n']
Hex: 89 47 52 50 48 01 0D 0A
```

`LoreGraph::has_valid_magic(bytes)` requires `bytes.len() >= 8` and exact match on `bytes[..8]`. When passed through MCP (`update_lore_graph`), you supply pure DSL text without the binary prefix; `to_grph_bytes()` prepends the magic header automatically when saving.

---

## Lexical Rules and Regex Grammar

Lines are trimmed individually. Blank lines and lines starting with `#` or `//` are ignored.

| Element | Exact Regex (`lore_graph.rs`) |
|---|---|
| Valid ID (`VALID_ID_RE`) | `^[a-zA-Z0-9_\-\.]+$` |
| Position helper (`POS_RE`) | `pos\s*\(\s*([-\d.]+)\s*,\s*([-\d.]+)\s*\)` |
| Size helper (`SIZE_RE`) | `size\s*\(\s*([-\d.]+)\s*,\s*([-\d.]+)\s*\)` |
| Generic attribute (`ATTR_RE`) | `([a-zA-Z0-9_]+)\s*=\s*(?:"([^"]*)"\|'([^']*)'\|([^\s,\]]+))` |
| Hex color (`HEX_COLOR_RE`) | `^#([0-9a-fA-F]{3}\|[0-9a-fA-F]{4}\|[0-9a-fA-F]{6}\|[0-9a-fA-F]{8})$` |
| `graph` statement (`GRAPH_RE`) | `(?i)^graph\s*(?:"([^"]*)"\|'([^']*)'\|(\S+))(?:\s*\[(.*)\])?\s*$` |
| `node` statement (`NODE_RE`) | `(?i)^node\s+([a-zA-Z0-9_\-\.]+)(?:\s*\[(.*)\])?\s*$` |
| `box` opener (`BOX_START_RE`) | `(?i)^box\s+([a-zA-Z0-9_\-\.]+)(?:\s*\[(.*)\])?\s*\{\s*$` |
| `followup` statement (`FOLLOWUP_RE`) | `(?i)^followup\s+([a-zA-Z0-9_\-\.]+)(?:\s*\[(.*)\])?\s*$` |
| Connector (`CONN_RE`) | `^([a-zA-Z0-9_\-\.]+)\s*(->\|<->\|--\|-x)\s*([a-zA-Z0-9_\-\.]+)(?:\s*\[(.*)\])?\s*$` |

Colors starting with `#` must match `HEX_COLOR_RE`. Non-hex color strings are validated via `RgbColor::from_css_str(c)` (CSS named colors). Empty color strings are treated as valid.

Note: Inside `parse_attributes`, `pos(x, y)` maps to `x`/`y`, `size(w, h)` maps to `w`/`h`, and any `key=value` where `key` is `"pos"` or `"size"` is skipped so it cannot overwrite the helper syntax.

---

## Statements and Attributes

### 1. `graph` Header

```text
graph "<Title>" [direction=LR|RL|TD|TB|BT]
```

- Default title if omitted: `"Untitled Graph"` (parser) or `"Story Lore Map"` (`LoreGraph::new()`).
- Allowed `direction` values (case-insensitive, stored uppercase): `LR`, `RL`, `TD`, `TB`, `BT`. Default: `LR`.

### 2. `node` Declaration

```text
node <id> [label="...", type="...", pos(x, y), size(w, h), color="#hex", shape=..., loreId="...", notes="..."]
```

Duplicate node IDs inside the same DSL update (overwrite) the earlier node entry in place.

| Field | Default | Allowed Values / Notes |
|---|---|---|
| `label` | `<id>` | Display text |
| `type` | `"concept"` | `character`, `location`, `event`, `item`, `faction`, `concept`, `plot_point` |
| `shape` | `"rounded"` | `box`, `rounded`, `diamond`, `ellipse`, `cylinder`, `hexagon` |
| `pos(x, y)` | `(0.0, 0.0)` | Floating-point canvas coordinates |
| `size(w, h)` | `(170.0, 75.0)` | Floating-point width and height |
| `color` | `"#3b82f6"` | Valid hex (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`) or CSS color name |
| `loreId` | `""` | Optional entity `id` in `lore/lore_data.json` |
| `notes` | `""` | Short inline note (untrusted project data) |

### 3. `box` Grouping Container

```text
box <id> [label="...", pos(x, y), size(w, h), color="#hex"] {
    <member_node_id_1>
    <member_node_id_2>
}
```

- Member lines inside `{ ... }` are trimmed with trailing `;` stripped and must match `VALID_ID_RE`.
- Closing `}` must appear on its own line (or start the line). Unclosed boxes fail parsing with `"Unclosed box declaration (missing '}')."`.
- Defaults: `pos(0.0, 0.0)`, `size(360.0, 240.0)`, `color="#6366f1"`.

### 4. Connector Statement

```text
<from_id> ->|<->|--|-x <to_id> [id="...", style=..., color="#hex", label="...", relation="..."]
```

| Attribute | Default | Allowed Values / Notes |
|---|---|---|
| Arrow operator | Required | `->` (directed), `<->` (bidirectional), `--` (undirected link), `-x` (broken/severed/opposed) |
| `id` | `conn_<from>_<to>_<n>` | Auto-generated index when omitted in DSL (`n` = 1-based connector count) |
| `style` | `"solid"` | `solid`, `dashed`, `dotted`, `thick` |
| `color` | `"#94a3b8"` | Valid hex or CSS color name |
| `label` | `""` | Edge text label |
| `relation` | `"related"` | Semantic relation key |

When calling `connect_nodes` programmatically (or via MCP `connect_lore_nodes`), duplicate `(from_node_id, to_node_id, label, arrow_type)` edges are silently skipped, and generated IDs use `conn_<from>_<to>` with numeric suffixes (`_2`, `_3`, ...) on collision.

### 5. `followup` Statement

```text
followup <node_id> [targetChapter=<int>, status="...", note="..."]
```

- `targetChapter`: `i32` (default `0`).
- `status`: string (default `"pending"`; grammar recommends `"pending|in_progress|resolved"`).
- `note`: string (default `""`).

---

## Valid Enum Summary Table

| Category | Exact Valid Values |
|---|---|
| Graph directions | `LR`, `RL`, `TD`, `TB`, `BT` |
| Node types (7) | `character`, `location`, `event`, `item`, `faction`, `concept`, `plot_point` |
| Node shapes (6) | `box`, `rounded`, `diamond`, `ellipse`, `cylinder`, `hexagon` |
| Arrow types (4) | `->`, `<->`, `--`, `-x` |
| Connector styles (4) | `solid`, `dashed`, `dotted`, `thick` |

---

## Auto-Layout Grid Math

`LoreGraph::auto_layout()` arranges all nodes in a square-ish grid when `autoLayout: true` is passed:

```text
start_x     = 60.0
start_y     = 80.0
col_spacing = 240.0
row_spacing = 130.0
cols        = max(1, ceil(sqrt(nodes.len())))

for i in 0..nodes.len():
    row = i / cols
    col = i % cols
    node.x = start_x + col * col_spacing
    node.y = start_y + row * row_spacing
```

With default node size `170.0 x 75.0`, this leaves `70.0` horizontal gap and `55.0` vertical gap between adjacent nodes.

---

## Cascade Delete Behavior

Calling `LoreGraph::remove_node(id)` performs a full cascade cleanup so no dangling references remain:

1. Removes the node matching `id` from `nodes`.
2. Removes every connector where `from_node_id == id` or `to_node_id == id`.
3. Removes `id` from every box's `member_node_ids`.
4. Calls `remove_followup(id)` to delete any followup targeting `id`.

---

## Complete Copy-Pasteable Example

```text
# Ensemble Lore Graph Definition (.grph)
# Format Specification: Ensemble Graph Language V1

graph "Harbor Arc Outline" [direction=LR]

# Nodes (Story Blocks)
node protag_maren [label="Maren Vance", type="character", pos(60, 80), size(170, 75), color="#3b82f6", shape=rounded, loreId="char_maren", notes="Dockyard archivist hiding the ledger."]
node ally_rowan [label="Rowan Hale", type="character", pos(300, 80), size(170, 75), color="#10b981", shape=rounded, loreId="char_rowan", notes="Former customs inspector."]
node item_ledger [label="Salt-Stained Ledger", type="item", pos(60, 210), size(170, 75), color="#f59e0b", shape=hexagon, loreId="item_ledger"]
node evt_blackout [label="Pier 7 Blackout", type="event", pos(300, 210), size(170, 75), color="#ef4444", shape=diamond, notes="Ch. 4 turning point."]
node loc_lighthouse [label="North Breakwater", type="location", pos(540, 145), size(170, 75), color="#6366f1", shape=box]

# Boxes (Grouping Containers)
box act_one [label="Act I: The Ledger", pos(30, 40), size(470, 280), color="#6366f1"] {
    protag_maren
    ally_rowan
    item_ledger
    evt_blackout
}

# Connectors (Relationships & Narrative Flows)
protag_maren <-> ally_rowan [id="conn_maren_rowan", style=solid, color="#10b981", label="uneasy truce", relation="alliance"]
protag_maren -> item_ledger [id="conn_maren_ledger", style=thick, color="#f59e0b", label="guards", relation="possession"]
item_ledger -> evt_blackout [id="conn_ledger_blackout", style=dashed, color="#ef4444", label="triggers", relation="cause"]
evt_blackout -x ally_rowan [id="conn_blackout_trust", style=dotted, color="#ef4444", label="breaks cover", relation="conflict"]
evt_blackout -> loc_lighthouse [id="conn_blackout_loc", style=solid, color="#94a3b8", label="forces retreat", relation="setting"]

# Narrative Follow-ups & Foreshadowing Targets
followup item_ledger [targetChapter=6, status="pending", note="Reveal missing folio page inside lighthouse vault."]
```

---

## Common Errors and Recovery

| Parser Error | Cause | Recovery |
|---|---|---|
| `Invalid .grph magic header` | File lacks leading bytes `89 47 52 50 48 01 0D 0A` | Save via Ensemble or prepend `GRPH_MAGIC_BYTES` when generating binary `.grph` files externally. |
| `Line N: Unrecognized .grph syntax` | Statement typo or missing `=` in attributes | Check keyword spelling (`graph`, `node`, `box`, `followup`) or connector operator (`->`, `<->`, `--`, `-x`). |
| `Line N: Invalid node type` / `shape` / `color` | Value outside allowed enum or malformed hex color | Match exact lowercase enum values and `#rgb`/`#rgba`/`#rrggbb`/`#rrggbbaa` colors. |
| `Unclosed box declaration (missing '}')` | Box `{` has no matching closing `}` line | Add `}` on its own line after the member node IDs. |
| `Line N: Invalid box member node ID` | Space, comma, or illegal char inside `box { ... }` | Put one node ID per line matching `^[a-zA-Z0-9_\-\.]+$`. |

---

## Related Pages

- [Lore Graph Overview](README.md)
- [Lore Database and MCP Workflow](lore-database-and-mcp.md)
- [`.ao3proj` and `.eff` Format Specification](../formats/ao3proj-and-eff-spec.md)
- [MCP Server Reference](../mcp/README.md)
