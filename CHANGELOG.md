# Aelm Changelog

The canonical release note for the **Aelm toolchain** as a whole — the
Cargo workspace, the `aelm` CLI, the VSCode extension, and the
`@alphaelements/aelm-renderer` npm package all bump in lockstep, and
this file is the cross-artifact record of what changed in each
release.

Per-store changelogs live next to each artifact's manifest:

- VSCode Marketplace surface: [`vscode-extension/CHANGELOG.md`](./vscode-extension/CHANGELOG.md)
- npm registry surface: [`web/renderer/CHANGELOG.md`](./web/renderer/CHANGELOG.md)

Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Versioning: [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html).
Authoring: [`knope prepare-release`](./knope.toml) consumes the
Conventional Commits between releases and produces the Unreleased
section below; reviewers polish the wording before the release tag is
cut via `scripts/release.sh`.

## [Unreleased]

## [0.8.0] - 2026-12-12

### Added

- **`aelm doc build` / `doc export`: Japanese text, font control and an external
  Typst CLI.** A subset of Noto Sans JP is bundled, so Japanese Markdown renders
  without installed fonts. The frontmatter keys `font` (alias of `font_sans`),
  `font_sans` and `font_serif` choose the body families. `--font-path <DIR>`
  (repeatable) and the `:`-separated `AELM_FONT_PATHS` add font directories,
  `--no-bundled-cjk-fonts` drops the bundled Japanese font, and `--typst-bin
  <PATH>` / `AELM_TYPST_BIN` compile with an external Typst CLI (0.12.0 or
  newer). New diagnostics: `E_DOC_008` (no Typst compiler), `W_DOC_004`
  (external CLI too old or unusable, built-in compiler used), `W_DOC_005`
  (font directory missing), `W_DOC_006` (font family not installed, or no CJK
  font available). The MCP `doc_build` / `doc_export` tools do not take the new
  options; the environment variables set for the MCP server still apply.

- **`aelm export-drilldown` and MCP `export_drilldown`: a hierarchical block
  diagram as one linked SVG per module level.** `aelm export-drilldown <file>
  --out-dir <dir>` writes `<Module>.svg` for the root and every module reached
  through module references (fixed depth limit 16, no depth option), wraps each
  resolved reference block in an `<a href="<Child>.svg">` link, and reports
  unresolved references (`E_DDN_001`), cycles (`E_DDN_002`) and over-deep chains
  (`E_DDN_003`) as diagnostics without linking them. `--json` returns the file
  list, the parent/child hierarchy and the diagnostics; the MCP tool returns the
  same envelope with each level's SVG text attached.

- **Monochrome default for `block_diagram`, `.astyle` colours per block.** A
  `stereotype: block_diagram` module is drawn in grey scale (frames, text,
  connections, arrows) instead of the colour theme; other stereotypes keep
  their colours. An adjacent or `--style` `.astyle` colours only what it names:
  `#BLOCK { fill_color: #rrggbb; stroke_color: #rrggbb; }` for a block, instance
  or group (a `#NAME` that names nothing is reported as `E_MON_001`), and
  `wire { color: #rrggbb; }` for connections. A colour that is not `#RRGGBB` /
  `#RRGGBBAA` (`red`, `#12345`) is reported as `E051` instead of being ignored;
  every stylesheet diagnostic prints the stylesheet path and line.

- **Stylesheet diagnostics on every surface; MCP `astyle_source`.** The
  `.astyle` mistakes above (`E050` syntax, `E051` colour, `E_MON_001` unknown
  `#NAME`) are reported with the same code and line by `aelm render`
  (stderr), `aelm pipeline` (JSON `diagnostics`, `success: false`), the WASM
  `get_group_diagnostics_with_style` export and the LSP for an open `.astyle`
  (checked against its sibling `.aelm`). The MCP `render_svg` / `render_png`
  tools take an `astyle_source` argument and return those diagnostics next to
  the image. A `circuit` module keeps its historical opaque block bodies
  whatever a stylesheet says; only a `block_diagram` takes `fill_color`.

- **Per-connection `edge_style` in `connections {}`.** A connection can end in
  `[line_style: dashed, arrowhead: triangle, label: "FB"]` (after `via:`,
  before `note:`) to change how that one wire is drawn: `arrowhead` /
  `arrowtail` / `endcap` / `line_style` / `line_width` / `label`, the same six
  keys as a `flow {}` edge. The block is presentation only: netlist, DRC and
  routing topology are unchanged, and a style-only edit does not re-route.
  Mistakes are `E_EDG_001` (empty `[]`), `E_EDG_002` (unknown key),
  `E_EDG_003` (unknown value), `W_EDG_004` (duplicate key, last wins) and
  `E_EDG_005` (`line_width` <= 0) and `W_EDG_006` (style block on a `==` bundle
  connection, which has no effect), each with `line:column` and a hint. CLI,
  WASM, LSP and the MCP `validate` / `render_svg` tools report and draw it
  identically.
- **Block frame style cascade (`border-style`, `stroke_width`).** A block's
  frame line width and line style now resolve per key through individual
  `#NAME {}` > enclosing-group `#NAME {}` (innermost wins, up to 8 levels) >
  global `* {}` > default, so `#POWER_DOMAIN { border-style: dashed; }` dashes
  every block inside it. `border-style` accepts `solid` / `dashed`;
  `stroke_width` must be greater than 0. An invalid value is `E_BST_002`
  reported at its declaration (the next layer applies), an unknown hyphenated
  key is `E_BST_001`, and nesting beyond 8 groups is `W_BST_003`. Styles never
  affect connectivity or DRC; existing diagrams render unchanged.

- **Block diagram sub-item flow endpoints, port bundles, and routed flow
  edges.** In `flow {}`, `IR.ModuleDef -> EST.NetlistBuilder` anchors each end
  on the named `items {}` row of its block; an undeclared sub-item is
  `E_BD_007`. `block(...) { ports { ... } }` ports are now routable pins, so
  `bundles { A.out == B.in }` between blocks routes as one bundle wire that
  meets the drawn port stubs. Flow edges are routed with right angles around
  intervening blocks (honouring `[arrowhead:, line_style:, ...]` edge styles),
  falling back to a curve plus a `flow:<from>-><to>` warning when no route
  exists. New example: `aelm examples` `block-items`.

- **Connector mate lines through module-reference boundaries.** A `<=>` mate
  whose endpoint names a module-reference instance now draws its harness line
  to the connector glyph on that reference's boundary.

- **Instance field display system.** `fields {}` blocks control which
  metadata is drawn on the schematic — standard fields (`designator`,
  `value`, `type_name`, `footprint`, `mpn`, `manufacturer`, `datasheet`,
  `description`), free-form custom metadata keys, and virtual
  format-only fields — declared once at the part level as a library
  default and optionally overridden per instance. Text position (`offset`),
  9-way anchor shorthand, rotation, and `format: "${field}"` composition are
  all configurable; stylesheets may additionally decorate a field's `color`,
  `font_size`, and `font_weight` via `fields.<id>.<prop>` selectors
  (structural properties are rejected from stylesheets with `W_STYLE_001`).
  In VS Code, field labels support drag-to-reposition and numpad (1-9)
  anchor selection. New CLI subcommands `aelm fields list` / `aelm fields
  set`, and a new MCP `set_field_display` tool plus an expanded
  `get_part_info` fields section, expose the same control from outside the
  editor. Existing circuits with no `fields {}` block render unchanged.

- **Timing chart `cursors {}` block.** Vertical cursor lines at any slot
  position (fractional allowed) with optional labels. Three height modes:
  `full` (all signals, default), `signals` (`from:` / `to:` signal range),
  and `absolute` (`y0:` / `y1:` in grid cells). Dashed lines (1.0/0.5 mm)
  distinguish cursors from the slot grid. Invalid cursors emit
  `E_TIMING_CURSOR` with the cursor id and reason.

- **Timing chart rendering quality (Phase 3-5).** Clock arrows align with
  edge slopes, inter-signal edge arrows snap to transition points, diamond
  bus transitions, dimension lines, grid/frame/separator decoration, and
  font hierarchy for head/foot/slot labels.

- **`aelm parts search` zero-match hint (t239).** When `--json` output has
  no results, the envelope now carries a `data.hint` field pointing at
  `list_symbols()`: a missing part name is a missing `part` definition, not
  a reason to draw a new `symbol {}` — aelm symbols are shared template
  references (`SymbolRef { template_name, params }`), not owned per-part.
  The MCP `search_parts` tool passes the same field through unchanged.

- **Discoverable public-module metadata.** Catalog `index-v1` entries may now
  publish additive description, author, license, parameter, and category
  fields without breaking legacy indexes. `aelm lib info --kind module`
  exposes the metadata in text and JSON, while the VS Code Activity Bar
  searches it and displays it in catalog previews.

- **Per-instance module override rendering.** Bare published-parameter
  references now retain IR provenance so `overrides {}` values affect the
  selected module instance's actual layout. `aelm layout` accepts
  `--instance-path Root/instance[/instance...]`, and VS Code hierarchy
  drill-down sends the same path through the WASM renderer. Compound
  expressions that depend on an overridable parameter are rejected with
  `E_PARAM_002` instead of silently rendering a stale value.

- **VS Code Activity Bar catalog GUI.** Multiple local and immutable
  cached-Git catalogs can be searched and filtered from a unified TreeView,
  including project-only mode, versions/yanked/lock state, favorites, and
  recent items. Sidebar thumbnails and pan/zoom editor previews render parts
  and modules through the real CLI and use a checksum-keyed 50 MB LRU cache.
  Confirmed GUI actions add+fetch dependencies without auto-placement, fork
  modules, inspect/update vendor content, edit published overrides, and open
  immutable definitions.

- **Editable local forks of external modules.** `aelm lib fork` copies a
  checksum-verified locked module and its relative dependency closure from
  `.aelm-vendor/` or the immutable shared cache into a new local path library,
  renames the selected module definition with AST spans, records
  `meta { forked_from { id, version, commit, forked_at } }`, and atomically
  adds the library to the project. It rejects public-scope names, collisions,
  path escapes, symbolic-link escapes, and non-empty output directories.
  `aelm lib fork-diff` compares the editable copy with the currently locked
  upstream and reports version/commit fallback failures. The MCP server
  exposes the same mutation as `fork_module`.

- **Project-bundled vendor library cache.** `aelm lib vendor` copies every
  `libraries {}` Git source's immutable content from the shared
  `~/.cache/aelm/git/` cache into a project-local `.aelm-vendor/packages/`
  directory (plus a `vendor-manifest.toml` recording origin/commit/checksum
  metadata), so a project directory becomes fully portable and buildable
  offline without a live network connection or a populated shared cache.
  `.aelm-vendor/`, when present, is preferred over the shared cache during
  library resolution (falling back per-library when a given entry was not
  vendored). `aelm lib vendor-status` reports freshness against `aelm.lock`
  and flags manual edits to the vendored copy (recommending `aelm lib fork`
  once that command ships). `aelm lib vendor-update` re-resolves
  `aelm.lock` and refreshes the vendored copy in one step. `aelm lib fetch`
  / `aelm lib update` now hard-error (downgradable via `--force`) when a
  newly resolved lock would leave an existing `.aelm-vendor/` stale.

- **Public library modules.** `aelm lib search`, `info`, and `list` now
  accept `--kind module` alongside their existing part catalog behavior;
  catalog JSON exposes immutable locators and dependencies for module-aware
  MCP and editor clients.

- **Block diagrams: rich block bodies with auto-scale, items, nesting,
  and styling.** `block(...)` instances now render a full body that
  grows to fit its content:
  - `items { }` rows are drawn under a separator beneath the title
    (UML-class-diagram style); the block auto-scales to fit them.
  - `background:` (CSS hex) fills the block, and `corner_radius:`
    (grid units) rounds its corners.
  - The block title is drawn inside the top of the body.
  - `display { }` nests child blocks visually inside a parent at their
    parent-relative `place:` offset. Display nesting is presentation
    only — no connection lines are drawn and the children take no part
    in nets or DRC; real electrical structure belongs in a
    drilled-down child diagram.

- **Block diagrams: boundary connectors.** A `block(...)` body may now
  declare `connectors { J1: connector(tag:, label:) { signals { } expose
  { edge:, pos: } } }`. Each exposed connector is drawn as one compact
  edge-connector glyph (a half-circle bump on the named edge, placed
  block-relative along that edge) with its tag/label inside the block,
  instead of listing every signal pin on the boundary. The block
  auto-scales so each connector's position fits on its edge.

- **Block diagrams: connector mates and propagation.** A module-level
  `connectors { J1 <=> J2 }` block mates two exposed connectors with the
  `<=>` operator, drawing a single thick line between their boundary
  glyphs to represent the physical harness. Exposed connectors propagate
  up the hierarchy (through type-reference drill-down only) until they are
  mated — a mated connector terminates and no longer appears at the layer
  above, mirroring a plugged-in physical connector. The engine enforces
  project-wide tag uniqueness, one-mate-per-connector, and checks signal
  name/direction compatibility between mated connectors, with diagnostics
  for duplicate tags, double mates, unexposed targets, and signal
  mismatches.

- **Block diagrams: DRC rules for blocks and connectors.** The DRC
  engine now validates block-diagram-specific constraints:
  - `E_BD_005`: referencing a `display {}` convenience-nested child
    block in `connections {}` or `bundles {}` is an error — display
    nesting is visual only; use type-reference drill-down for real
    connections.
  - `W_BD_104`: block ports declared via `ports {}` but not connected
    in any `connections {}` or `bundles {}` entry emit a warning.
  - `W_CN_104`: a connector with neither `expose {}` nor a `<=>` mate
    emits a warning — it is unreachable from outside the module.
  - Connector propagation diagnostics (`E_CN_002` duplicate tag,
    `E_CN_003` re-mate, `E_CN_004` unexposed target, `W_CN_101`
    signal name mismatch, `W_CN_102` direction conflict) are now
    surfaced through the DRC check pipeline.
  - `DrcConfig` gains `check_block_diagram` and `check_connectors`
    flags (both default `true`) to selectively disable these checks.
  - The `E_BD_005` code was previously misused for `rot:` / `mirror:`
    rejection on blocks and flow_nodes; that check is now `E_BD_006`.

- **Block diagrams: drill-down integration and visual differentiation.**
  Block diagrams now distinguish, both visually and in the editor, between
  a block that has an implementation and one that does not:
  - A resolved module reference (`AMP1: Amplifier`) renders a `≡`
    drill-down icon at its bottom-right; `F12` / `Ctrl+Click` opens the
    referenced module. An unresolved reference renders with a dashed
    border and a `!` warning icon; a leaf `block()` primitive draws plain
    with no icon and is not drillable.
  - The hierarchy depth limit was removed — modules and blocks can now be
    nested to arbitrary depth. Only circular references are rejected
    (`E_HIR_001`).
  - `block()` and `flow_node()` primitives now appear in the editor
    outline (Document Symbols) as children of their module, alongside
    regular instances and nets.

- **Block diagrams: edge-style customization.** Connection and bundle
  edges now accept `arrowhead:`, `endcap:`, and `line_style:` properties
  that override the default arrow and line rendering. Supported
  arrowheads: `arrow` (default), `diamond`, `circle`, `none`.
  Line styles: `solid` (default), `dashed`, `dotted`.

- **Block diagrams: module-reference blocks.** Instances that reference
  another module (`AMP1: Amplifier`) now render as properly sized block
  bodies with per-side port layout. Ports declared via `ports {}` on
  the referenced module appear as labelled stubs on the matching block
  boundary side, with slot-based spacing that adapts to port count.
  The block body auto-scales to fit all ports and the title text.

- **Block diagrams: bundle name label positioning.**
  `BundleStyle.label_position` (`start` / `middle` / `end`) controls
  where bundle-name labels appear along bundle edges.

- **Block diagrams: connector pin-assignment DRC.** Three new DRC rules
  strengthen connector quality:
  - `W_CN_105`: a connector signal without an explicit `pin:` assignment
    emits a warning.
  - `E_CN_007`: duplicate `pin:` numbers within the same connector are
    an error.
  - `E_CN_008`: mated connectors whose pin assignments do not match
    (by signal name) are an error.

- **Block-diagram examples.** Three complete block-diagram samples added
  to `examples/`: basic, intermediate (with drill-down), and advanced
  (edge styles + connectors). The all-phases fixture
  (`tests/fixtures/block_all_phases.aelm`) now covers P0–P11.

- **Block diagrams: nested real-connection children with
  `block(...) { instances {} }` (BD-BlockDiagram §6.2.1, v3).** A
  `block(...)` primitive can now own its own `instances {}` (part /
  module-ref / block / flow_node) and `connections {}` directly. The
  children render inside the parent block's frame at local
  coordinates (their `place:` is offset from the block's top-left)
  while joining the outer module's electrical graph for DRC, netlist,
  and propagation. This gives the author one syntax that does both
  visual grouping (previously `display {}`, electrically inert) and
  real wiring (previously only at module top level). The block
  bottom-up auto-scale grows to enclose the children. A new sample
  `examples/bd-block-nested/system.aelm` shows the form.

- **Block diagrams: v3 nested children are interactive (BD-BlockDiagram
  §6.2.1).** Clicks now land on the inner child inside a `block(...) {
  instances { ... } }`, not the parent block. Each nested instance is
  selectable, highlightable, and drag-movable inside its parent's
  frame, lockable via `lock:`, and deletable — the same operations
  the `display {}` children already had. Drags rewrite the child's
  parent-relative `place:` via `apply_block_nested_child_move`
  (scoped to v3 nested-child positions so a top-level
  `module { instances { ... } }` entry with the same name is never
  accidentally rewritten).

- **Block diagrams: module-ref boundary connectors propagate visually
  (BD-Connector §6, v3.1).** A module-ref placed in a parent
  block-diagram now draws the *child* module's exposed connectors as
  label-only glyphs on its outer boundary, matching where their
  physical connections come out. Previously the propagation was
  electrical only — DRC and mate resolution saw the connector but the
  canvas did not, so an `MCU: Mcu` block had a blank edge even when
  `Mcu` declared a `J_A: connector(... expose { ... })`.

- **Block diagrams: `InteractiveKind::BlockNestedChild` (v3.2-C).**
  V3 nested children (`block(...) { instances {} }`) now emit a
  distinct `block_nested_child` kind in the interactive projection
  instead of sharing `block_display_child`. The WebView hit-test and
  gesture dispatch distinguish them without relying on ID prefix
  parsing alone.

- **Block diagrams: grandchild recursive support (v3.2-B).** Blocks
  nested inside blocks (`block { instances { block { instances { R1 }
  } } }`) are now hit-testable, selectable, and emit correct
  `InteractiveItem` entries with multi-level ID paths
  (`block_nested_child:OUTER/INNER/R1`). Reverse-sync (move / lock /
  delete) already supported arbitrary nesting depth and required no
  changes.

- **Block diagrams: standalone module boundary connectors (v3.2-A).**
  Rendering a module standalone (`aelm render -m Mcu`) now draws its
  module-level exposed connectors as edge glyphs on the layout bounds,
  previewing where they will appear when the module is used as a
  module-ref in a parent diagram.

- **`aelm analyze geometry`: post-render geometry debug + automated
  Findings.** A new `analyze` subcommand exposes rendered-geometry data
  (shapes/texts/pins, `InteractiveItem` bboxes) as structured JSON for
  CLI/MCP consumption, so drawing correctness can be checked
  mechanically instead of only by eye. Four initial checks run by
  default and report `findings[]` (paired with `severity`/`confidence`,
  mirroring DRC diagnostics): `grid-alignment` (pin tips on-grid),
  `text-interference` (overlapping text/shape bboxes),
  `line-interference` (wires/stubs crossing text or symbol bodies), and
  `bbox-consistency` (interactive hit-box vs. actual drawn geometry,
  both overflow and oversized-padding directions). `--raw` includes the
  full geometry dump, `--findings-only` drops the `interactive_items`
  projection for a lean payload, and `--severity <error|warning|info|hint>`
  sets the reporting threshold (default: warning and above).

- **Block diagrams: frameless visual-grouping variant (`shape: none`).**
  `block(shape: none) { instances { ... } }` renders as a plain visual
  group with no border — only its own label text and its children draw.
  Electrical integration, local coordinates, and auto-sizing are
  unchanged from a normal `instances {}` nest; only the border draw
  step is skipped. Intended for grouping instances that are
  electrically independent but should read as one cluster (e.g. a
  decoupling-cap cluster next to an IC), without implying drill-down or
  module semantics. A frameless block can still contain a drillable
  child (an instance whose type resolves to a module definition) — the
  child's own border, label, and drill-down indicator render normally,
  independent of the parent's frameless styling. The label doubles as
  a click/drag handle for the whole group: clicking it always selects
  and moves the parent, even when children are packed edge-to-edge and
  would otherwise cover the entire clickable area; hovering the
  margin around a frameless group previews its selectable bounds with
  a thin dashed outline.

- **CLI: `aelm render` now accepts `.aproj` project files.** When given
  a `.aproj` file, all sheets in the project's `sheets {}` tree are
  rendered in one command, producing one output file per sheet
  (`<sheet_name>.<ext>`) in the output directory. Existing per-sheet
  `.aelm` rendering is unchanged.

- **SVG pin candidate suggestion.** `aelm lib suggest-pins <src.svg>`
  analyses an SVG file without `<aelm:pin>` elements and lists all
  vertices and edge midpoints with recommended directions, so an AI or
  GUI can choose which points to promote to real pins before calling
  `aelm lib compile`. The MCP tool `suggest_symbol_pins` exposes the
  same capability.

### Fixed

- **VS Code catalog GUI previews now follow the active color theme.** Part
  and module previews in the AELM Catalog were always rendered with the
  light-theme black stroke color, making symbols nearly invisible against a
  dark editor background. `aelm parts info --render-symbol` gained a
  `--theme light|dark` flag (module previews already had `aelm render
  --theme`), and the VS Code extension now detects the WebView's actual
  background luminance and re-renders automatically on theme change.

- **stdlib `Capacitor` symbol: pin positions now land on the half-pitch
  grid.** The pin base was `±0.15` grid units (`0.381mm`) — off the
  `1.27mm` half-pitch grid every other stdlib 2-terminal symbol (e.g.
  `Resistor`) already respects — which fired a false-positive
  `grid-alignment` geometry warning on every circuit placing a
  `Capacitor` instance. Pin bases now sit at `±0.5` grid units; a short
  connector line bridges the unchanged plate visuals (`±0.15`) to the
  new pin base, so the rendered symbol is pixel-identical.

- **stdlib `CapacitorPolarized`, `Crystal`, and `LED` symbols: pin
  positions now land on the half-pitch grid.** Same bug class as the
  `Capacitor` fix above (`CapacitorPolarized` pin base was `±0.15` grid
  units, `Crystal` was `±0.28`, `LED` was `±0.3` — all off the `1.27mm`
  half-pitch grid), each firing a false-positive `grid-alignment`
  geometry warning on every circuit placing one of these instances.
  Pin bases now sit at `±0.5` grid units for all three; a short
  connector line bridges each symbol's unchanged visual geometry to
  the new pin base, so the rendered symbols are pixel-identical.

- **Block diagrams: connector boundary no longer leaks per-signal
  text.** The upper-layer boundary now shows only the connector's
  `label` (or `tag`) — for example `UART` — as required by
  BD-Connector §8 ("external side: simplified glyph + tag/label
  only"). The individual signal list (`tx [1]`, `rx [2]`, `gnd [3]`)
  belongs in the drill-down view and is no longer drawn on the parent
  block boundary.

- **Block diagrams: connector mates now resolve across nested
  drill-down.** Connector DRC (`E_CN_002`/`E_CN_003`/`E_CN_004`,
  `W_CN_101`/`W_CN_102`) previously ran propagation with an empty
  module map, so a connector defined at a deeper drill-down level
  could not be mated by a `<=>` at the top level — `E_CN_004` fired
  even on a well-formed hierarchy. The propagation engine now
  receives the full module map and resolves connectors across the
  whole drill-down chain, as specified by BD-Connector §6.3. A new
  `run_drc_with_modules` API exposes this behaviour to callers that
  hold the full module set; `run_drc` keeps the previous
  single-module signature.

- **Markdown Preview: flow-chart arrowheads no longer render as
  oversized triangles in dark themes.** The injected theme CSS now
  sets `fill: currentColor; stroke: none` on filled `<polygon>`
  elements, preventing the SVG-default `stroke-width: 1` from
  inflating arrowheads into shapes that obscure process-node
  rectangles.

- **Net taps: `bind` keyword for implicit-supply auto-connection.** A
  net tap can now be written `G1: net GND bind` (or
  `bind(radius: N)` for an explicit search radius) to auto-connect
  every unconnected, electrical-type-compatible pin within range at
  save/build time, instead of requiring an explicit `-> GND` wire per
  pin. Resolution runs after layout (tap positions are known) and
  before routing:
  - candidates are filtered by `PartDef` pin electrical type
    (Power/Ground taps only bind `Power`/`Ground`/`Passive` pins)
    before distance is even computed;
  - ties between same-net taps break by Manhattan distance ascending,
    then tap ID ascending, so results are deterministic;
  - a pin within radius of bind taps on two *different* nets is a
    hard `E_BIND_001` error — auto-bind refuses to guess;
  - every synthesized wire carries `ConnectionOrigin::AutoBind { tap_id,
    distance }` provenance and emits an informational `I_BIND_001`
    diagnostic, so the decision is inspectable and never silent.
  Default search radius is 20 grid units (50.8 mm at the standard
  2.54 mm pitch).

- **Routing: `directional_sequential_astar` no longer fails outright on
  dense-pin-row circuits.** The directional backend's 2-endpoint-plus-`via:`
  routing branch (`route_waypoint_chain`'s `PinGranular` case) called only
  the tier-1 pin-granular foreign-tip predicate with no fallback, unlike
  every other directional routing path — a leg whose only tier-1 route
  crossed a same-component sibling pin's own stub corridor (the RP2350A/
  USBMicroB dense-pin-package shape) failed the whole net outright instead
  of escalating to the tier-2/tier-3 fallbacks already used elsewhere. It
  now escalates through the same 3-tier cascade
  (`route_edge_with_retry_directional`) as the rest of the backend.
  Separately, the mid-route foreign pin-stub-crossing detector
  (`route_path_pin_wire_crossing_diagnostics`) was scanning a wire's own
  endpoint cells, not just its middle segments as documented — on a
  densely-packed pin row, a wire's own endpoint cell can be a
  multi-owner stub-corridor cell shared with a neighboring pin, which the
  detector misread as a foreign crossing and fed into the conflict-directed
  rip-up loop as an unfixable "violation" (rip-up cannot resolve a
  crossing baked into the pin's own position). Both fixes measurably
  improve `circuits/pochi-dio/mcu.aelm` under `directional_sequential_astar`:
  routing failure to 0 errors, 79 spurious warnings to 0, and wire-vs-label
  fallback ratio from 22/103 to 66/103 (sequential routes 103/103 as real
  wires — full parity is not yet reached, tracked separately).

### Changed

- **`.aproj` `sheets {}` is now a flat list with a `main:` root.** The nested
  `"system.aelm" { "board.aelm" }` form is no longer accepted; write
  `sheets { main: "system.aelm"  "board.aelm" }` instead. Without `main:` the
  first entry is the root. The drill-down hierarchy comes from module-reference
  types inside the sheets, not from the project file. The VS Code extension's
  sheet pre-loader reads the new shape.

- **stdlib: `Photodiode`, `Phototransistor`, and `Optocoupler` are now
  defined only in `optical.alib`.** These three parts were previously
  duplicated in both `semiconductor.alib` (pins: `anode`/`cathode`,
  `C`/`E`, `a`/`k`/`c`/`e`) and `optical.alib` (pins: `a`/`k`, `c`/`e`)
  with inconsistent pin casing between the two copies. The
  `semiconductor.alib` copies were removed; `optical.alib` is now the
  single canonical definition, and its lowercase pin names
  (`a`/`k`/`c`/`e`) are the ones to use. If an existing circuit has
  `use "semiconductor.alib"` and references one of these three parts,
  add `use "optical.alib"` — the DRC-E009 "unresolved part reference"
  error for these specific part names now includes this migration hint.

- **Routing: nets with `electrical_type: power/ground` now render in
  label mode regardless of name pattern.** Previously the wire/label
  auto-switch (`determine_render_mode`) only recognized power/ground
  nets by hardcoded name patterns (`VCC`, `VDD`, `GND`, ...), so a net
  declared `power` or `ground` in a module's `nets{}` block with a
  non-matching name (e.g. `DVDD_CORE: power`) routed as a plain wire
  instead of a label. The declared `electrical_type` is now consulted
  first; name-pattern matching remains a fallback for nets that don't
  declare one, so existing undeclared `VCC`/`GND`-style nets are
  unaffected.

- **Block diagrams: connector mate model.** Connectors now belong to the
  child block that owns them and are drawn on that child's own boundary —
  including when the child is nested inside a parent block at any depth. A
  parent never re-publishes a child's connector onto its own surface; the
  child block must be incorporated inline for its connector to appear.
  Connectors mate with `connectors { A.B.J1 <=> C.J2 }` using the full
  inline-block dot-path, and a single harness line is drawn between the two
  glyphs. The earlier multi-level `interfaces {}` / `surface {}` visibility
  gate is removed. Drilling into a child still shows the connector expanded
  as a housing with its signal pins.

- **Project sheets validated independently.** Each `.aproj` `sheets {}`
  drill-down view is checked as its own self-contained top-level view, so a
  connector-bearing sheet that incorporates its children inline no longer
  reports a false "not incorporated by the root" error (`E_CN_010`).

- **Large file splits (SRP refactoring).** Six oversized source files
  were split into responsibility-based submodule directories:
  `reverse_sync.rs` (10 k → 7 sub-modules), `ir_builder.rs` (9 k → 8),
  `ast_builder.rs` (6 k → 7), `schematic.rs` (8 k → 8),
  `lib.rs` in aelm-wasm (8 k → 9), and `custom-editor.ts` (4 k → 10).
  Public APIs and behaviour are unchanged.

- **Interactive core: registration-based design.** Introduced
  `AnnotationKindDef` registry and `move-handler-factory.ts` strategy
  table so that adding a new annotation kind requires only a table
  entry, not per-kind handler functions.

- **Routing: `wavefront_negotiated` reinstated as an implemented `router_profile`.**
  A prior draft of this changelog entry (pre-t325) removed
  `wavefront_negotiated` as unusable; it was reinstated and brought to a
  usable quality bar under t325's PoC effort instead. `router_profile` now
  recognizes six tokens (`sequential_astar`, `directional_sequential_astar`,
  `partitioned_parallel`, `negotiated_astar`, `wavefront_negotiated`,
  `dijkstra_oracle`), five of which are implemented (`dijkstra_oracle`
  remains reserved/unimplemented). See `scripts/check-router-profile-doc-sync.sh`
  (below, under Internal) for the gate that keeps this token list in sync
  with `aelm-mcp/docs/dsl-reference.md` and
  `wiki/Reference/AI-DSL-Reference.en.md` going forward.

### Tests

- **Interactive ops E2E suite (162 tests).** `interactive_ops_e2e.rs`
  (50 tests) and `interactive_ops_extended_e2e.rs` (112 tests) cover
  all `ReverseSync` operations — move, rotate, lock, visibility,
  delete, wire reconnect, vertex move — plus roundtrip IR verification,
  composite sequences, hit-test/bounds integration, and edge cases.

- **Capability matrix.** `interactive_capability_matrix.rs` (4 tests)
  pins the `InteractiveItem` capability sets for note, plot, calc_var,
  and figure kinds.

- **Nested drill-down × port / bundle / connector coverage.** Four
  single-concern fixtures (`tests/fixtures/drilldown_*.aelm`) plus
  6 DRC integration tests
  (`crates/aelm-drc/tests/nested_drilldown_connectivity.rs`),
  4 render pipeline tests
  (`crates/aelm-render/tests/nested_drilldown_render.rs`), and
  3 CLI E2E tests verify that plain ports, bundle ports, and
  connectors each propagate independently and together through up
  to 3 levels of module-reference drill-down.

### Internal

- **`router_profile` doc-sync gate.** `scripts/check-router-profile-doc-sync.sh`
  (wired into `lefthook.yml`'s `pre-push` hook) fails the push if the
  `router_profile` token set diverges between
  `aelm-render::routing::problem::RouterProfile::ALL`, `aelm-ir`'s
  `RouterProfile::from_dsl_str`, `aelm-mcp/docs/dsl-reference.md`, and
  `wiki/Reference/AI-DSL-Reference.en.md`. Closes the gap that let
  `wavefront_negotiated` ship undocumented in both files when it was
  reintroduced — three separate review agents had to catch the same drift
  by hand. A matching `crates/aelm-render/src/routing/problem/tests.rs`
  pair of unit tests pins `RouterProfile::ALL`'s length and variant names
  so a forgotten `ALL` entry fails locally, not just at push time.
- **`circuits/waypoint-free/` fixture.** A new real-circuit fixture with no
  `via:` waypoints in any connection, added so `wavefront_negotiated`
  (which does not support waypoints) has a fixture it can actually route,
  alongside the existing waypoint-heavy `circuits/pochi-dio/` fixtures.
  Verified to route successfully under all 5 implemented backends
  (`sequential_astar`, `directional_sequential_astar`,
  `partitioned_parallel`, `negotiated_astar`, `wavefront_negotiated`).
- **N-way routing-backend comparison harness.**
  `crates/aelm-cli/tests/routing_backend_comparison.rs` gained a
  `RouterProfile::ALL`/`is_implemented`-driven N-way comparison
  (`IMPLEMENTED_PROFILES`, `test_compare_all_backends_on_mcu`) alongside
  its original 2-way `mcu-direct-wiring.aelm` tests, so adding a 6th
  backend extends the comparison automatically instead of needing a new
  hand-written pairwise test.
- **`wavefront_negotiated` convergence-check perf fix.** Net-convergence
  bookkeeping in `routing/backend/wavefront/{growth,negotiate,union_find}.rs`
  switched from `Vec<NetId>`/O(n) linear scans and per-call `UnionFind`
  clones to a maintained component counter (O(1) `all_merged`) and
  `HashSet`-backed converged-net tracking (O(1) membership), removing
  redundant `.clone()` calls in the per-superstep hot loop.
- **Directional backend: `route_waypoint_chain`'s `PinGranular` branch now
  escalates past tier 1.** Previously it called only
  `find_route_avoiding_foreign_tips_directional` (hard-blocked tier 1) with
  no fallback, on the assumption that its caller already had a last-resort
  escape hatch — true only for `route_edge_with_retry_directional`'s own
  call sites, never for `route_waypoint_chain` itself. That made the
  directional backend's `via:`-waypoint path stricter than every other
  directional routing path, failing `circuits/pochi-dio/mcu.aelm`'s dense
  RP2350A pin-row net (`U1.iovdd_4 -> V_IOVDD_4.pin via: (73, 65)`)
  outright instead of falling through to tier 2/3. Fixed to call
  `route_edge_with_retry_directional` (the same 3-tier cascade every other
  directional path already uses); `mcu.aelm` now routes successfully under
  `directional_sequential_astar`, and the previously-`#[ignore]`d
  `test_directional_waypoint_branch_uses_pin_granular_foreign_tip_exemption`
  is re-enabled.
- **Test suite speed.** `scripts/gate.sh`'s test step now runs on
  `cargo-nextest` (parallel test binaries) instead of plain `cargo test`,
  the removed `wavefront_negotiated` backend's own E2E coverage is gone,
  and `aelm-render`'s A*-routing hot path now builds with `opt-level = 2`
  under the `dev`/`test` Cargo profiles (the shipped `--release` profile is
  unaffected). Combined effect: the full workspace suite drops from ~232s
  to under 20s, and `aelm layout` on a moderately complex circuit drops
  from ~10s to ~1s under a plain (non-release) local build.
- **`docs/project-map.toml` and the lefthook pre-commit gate that
  regenerated it are removed.** The auto-generated project map went
  unconsulted in practice; code navigation now relies on `grep`/`Read`
  directly.

## [0.7.4] - 2026-08-29

### Fixed

- **Routing: wires no longer pass through foreign pin stubs (t307).**
  All routing backends (A*, directional, sequential) now treat pin stubs
  belonging to other nets as obstacles. Previously a wire routed for net A
  could run through the stub of a pin belonging to net B, creating a
  visually misleading overlap that looked like an unintended short. The
  obstacle map marks each stub segment as blocked for every net except
  the stub's own, so routing detours around foreign stubs while still
  allowing same-net wires to reach their own pins.

- **Routing: junction dots generated where same-net wires pass through
  pin stubs (t312).** When a routed wire for net N legitimately passes
  through the stub of another pin on the same net N, a junction dot is
  now rendered at the crossing point. Previously the crossing was
  visually ambiguous — it looked identical to wires that merely overlap
  without connecting.

- **VS Code: error/warning text overlays removed from the canvas
  (t304).** DRC errors and warnings previously rendered as Rust-side
  text overlays directly on the schematic canvas, duplicating the
  information already shown in the VS Code Problems panel. The overlays
  are removed; all diagnostics are now unified in the Problems panel.

### Changed

- **Routing: A* search and DRC overlay optimized for congested circuits
  (t305).** The A* heuristic and obstacle lookup are faster on circuits
  with many pins in close proximity, reducing layout time on congested
  boards. DRC overlay rendering skips redundant passes.

## [0.6.0] - 2026-05-21

### Added

- **WASM renderer: interactive recalculation API**
  (`@alphaelements/aelm-renderer`). Four new source-level WASM
  functions that let browser-side consumers extract calculation
  inputs, evaluate formulas with overridden variable values, and
  re-render diagrams — all without re-running layout or routing:
  - `list_calc_inputs(source)` — returns calc variable / formula
    metadata for building input UIs.
  - `list_plots_from_source(source)` — returns plot axis and trace
    metadata.
  - `evaluate(source, overrides)` — re-evaluates formulas and plot
    traces after variable changes (target < 100 ms).
  - `render_with_overrides(source, overrides, config)` — one-shot
    SVG rendering with overridden variables.
- `EvaluatedValue::try_parse` in `aelm-ir` — parses user input
  strings into typed values (`"10k"` → `Si(10, Kilo)`,
  `"42"` → `Integer(42)`).

## [0.5.1] - 2026-05-20

### Added

- **CLI binaries in GitHub Releases.** Each `v*` tag now builds and
  uploads pre-compiled `aelm` CLI binaries for Linux x86_64, macOS
  aarch64 (Apple Silicon), and Windows x86_64. Archives include a
  SHA256 checksum file. This unblocks `aelm-mcp` users who previously
  had no way to obtain the CLI without access to the private source
  repository.
- **AI integration (MCP) section in the VSCode extension README.**
  Documents how to download the CLI, install the `aelm-mcp` MCP
  server, and configure Claude Code / Claude Desktop / Cursor.

## [0.5.0] - 2026-05-20

### Added

- **Interactive `calcs {}` block.** A new annotation kind that
  embeds editable variables and live formula results directly on
  the schematic canvas. Variables (`R: var 10k type: Ohm`) render as
  bordered text-input boxes; formulas (`fc: formula "1/(2*pi*R*C)"
  display: "$f_c = {fc}$ Hz"`) compute against the current variable
  environment and re-typeset their KaTeX `$...$` math fences through
  the same glyph pipeline as notes. Editing a variable in the
  WebView updates the source `var` value and re-evaluates dependent
  formulas without re-running parse / layout / routing. Chained
  formulas resolve through dependency-ordered evaluation; cycles,
  duplicate ids, unknown identifiers, and malformed expressions
  surface as `E_CALC_001`–`E_CALC_006` diagnostics. Variable and
  formula entries can be dragged, locked at any `lock:` level,
  hidden via `visible: false`, and deleted from the canvas;
  reverse-sync writes preserve indentation and adjacent hints.
  Example: `examples/calc-lpf.aelm` (RC low-pass cut-off frequency
  + ω calculator).
- **Circuit analysis commands.** Five new read-only `aelm analyze`
  subcommands surface project structure for tooling and agents.
  `aelm analyze summary` reports per-module instance / connection / net
  counts, the parts used (with category and quantity), a DRC error /
  warning summary, and a complexity estimate. `aelm analyze netlist`
  extracts the net connectivity graph — each net's name, electrical
  type, and member pins — derived from the union-find net map.
  `aelm analyze bom` generates a bill of materials grouped by part and
  value, with reference designators, footprint, and quantity.
  `aelm analyze connectivity` reports isolated instances and per-net
  fan-out. `aelm analyze extract --instances A,B,C` emits a standalone
  module containing only the requested instances and their mutual
  connections. All accept a file path or `--stdin` and honor the unified
  `--json` envelope.
- **Part, symbol, and example discovery commands.** Three new CLI
  command groups let tools and humans browse the library surface
  without authoring a circuit. `aelm parts list|info|search` enumerates
  parts from the stdlib and any user libraries (`-L <dir>` or
  `--from <file>.alib`), with fuzzy search over name, description,
  categories, and MPN, and an optional inline symbol SVG via
  `--render-symbol`. `aelm symbols list|info|render` enumerates the
  built-in symbol templates plus user-defined `symbol {}` blocks,
  grouped by category, and renders any template to a standalone SVG
  (`--params left=4,right=4` for parametric symbols). `aelm examples
  list|get` browses the bundled example circuits, returning source and
  an optional rendered SVG. All three honor the unified `--json`
  envelope.
- **MCP-friendly CLI: structured JSON, stdin piping, dry-run.** Every
  command can now emit a unified `{ success, data, diagnostics }` JSON
  envelope via the global `--json` flag, and read source from a pipe via
  `--stdin` (`parse`, `check`, `fmt`, `layout`) — eliminating temp files
  for programmatic consumers. `fmt` gains `--output -` for stdout-only
  formatting; every `apply-*` command gains `--dry-run` (write the
  modified source to stdout, leave the file untouched) and `--json`
  (modified source plus a per-line change diff). `lib validate --json`
  reports lint findings as structured data. A new `aelm pipeline`
  compound command runs `parse`, `check`, and `render` stages in one
  process (`--stages parse,check,render`), sharing the parse result so
  it is markedly faster than three separate invocations; SVG is embedded
  as text and PNG as base64 in the JSON output. Diagnostic spans in JSON
  output use `{ line, column, length }`. Existing text/in-place behavior
  is unchanged when the new flags are absent.
- **MCP server (`aelm-mcp`).** A standalone Model Context Protocol
  server (`aelm-mcp` submodule) exposes the full Aelm toolchain to
  AI agents over stdio. 34 tools (parse, validate, format, render
  SVG/PNG, parts/symbols/examples catalog, project analysis, dry-run
  edit, scaffold generation, structural diff, batch render, style
  preview, placement suggestions, calc evaluation, pattern search,
  circuit similarity), 7 workflow prompts (design, review, debug DRC,
  part selection, tutorial, explanation, interactive design loop), and
  6 embedded reference-doc resources. Built on `rmcp 1.7`, invokes
  the `aelm` CLI via subprocess. Version lockstep with the parent
  workspace via `scripts/release.sh`.
- **Signal connection labels.** Five new builtin symbols
  (`signal_label_input`, `signal_label_output`, `signal_label_bidir`,
  `signal_label_tristate`, `signal_label_passive`) for annotating signal
  direction on nets. Nets declared as `input`/`output`/`bidirectional`/
  `passive` now default to the corresponding signal label shape instead
  of `power_flag`. New `stdlib/parts/signal.alib` provides matching
  stdlib parts.
- **Calc variable label position.** Calc `var` entries accept a new
  `label_pos: above | below | left | right` inline hint (and the
  matching `label_pos:` declaration inside the stylesheet `calc_var`
  selector) to relocate the variable name + unit label relative to the
  input box. Defaults to `above` for backwards compatibility. Inline
  hint wins over the stylesheet value.
- **Calc-driven plot expressions.** Trace expressions inside
  `plots {}` now resolve any identifier defined in the same module's
  `calcs {}` block. Editing a variable in the WebView reflows every
  dependent plot without re-running parse / layout. The sweep variable
  `x` always wins over a same-named calc identifier.
- **Logarithmic plot axes.** Any axis accepts `log: true`. Sampling,
  coordinate mapping, and tick generation all switch to log10 — Bode
  magnitude/phase, impedance plots, thermal response, dynamic range
  and other multi-decade engineering plots render correctly without
  any data-side transformation. Works on x / y / y2 independently;
  data points with non-positive coordinates on a log axis are skipped.
- **Minor (sub) grid lines.** Plot axes accept `sub: true` (log axes
  draw 2×–9× lines per decade) or `sub: <N>` (linear axes divide each
  major interval into N parts), rendered as faint lines beneath the
  major grid.
- **Expression-driven axis range and scale.** `range:` and `scale:`
  accept expressions referencing calc identifiers
  (e.g. `range: fc / 100 .. fc * 100`), resolved against the live calc
  environment at plot-evaluate time, so a plot's window tracks its
  component values automatically. Numeric literals continue to work
  unchanged.
- **Calc box and formula styling.** Calc `var` boxes and `formula`
  cards honour `style { font_size; background; font_weight }`. Boxes
  scale with the font size and grow with the value width; variable
  name labels render bold by default (opt out with
  `font_weight: normal`).

### Changed

- **Calc rendering is theme-aware.** Calc variable boxes and formula
  cards now pick a light or dark palette directly from the host theme,
  so labels and values stay legible (near-white) against a dark canvas
  instead of relying on a post-render colour remap. Plot major/minor
  grid contrast in dark mode was also tuned up.

### Fixed

- **Net-tap drag duplicates `place:` clauses.** Moving a net-tap that
  had a `{ label_offset: ... } place: ...` shape used to append a
  second `place: (gx, gy)` clause every drag because the reverse-sync
  helper stopped at the first `{`. The post-body `place:` is now
  located and updated in place.

- **Calc block drag uses world coordinates.** Earlier drag handlers
  passed `(0, 0)` as the source position, so the first drop after a
  reload could snap to a stale offset. Drags now hand the current
  centre and snapped target centre to the reverse-sync mover, so
  the rewritten `place:` matches the on-screen position exactly.

## [0.4.2] - 2026-05-19

### Added

- **Parametric curves, patterns, and mirror figures.** New
  `parametric`, `pattern`, and `mirror` figure kinds extend the
  `figures {}` block. Parametric curves accept `x:` / `y:` expressions
  in `t` (with `sin`, `cos`, `pow`, `atan2`, `min`, `max`, `abs`,
  `sqrt`, `exp`, `log`) sampled over a `t: (start, end, step)` range
  and rendered as polylines or dot clouds (`connect: line | none`).
  Patterns replicate a source figure on a `rotate:` or `axis_replicate:`
  (grid) axis. Mirrors emit a reflected copy across `axis: x` /
  `axis: y` or an arbitrary `axis_line: from (x1,y1) to (x2,y2)`. Source
  figure `place:` offsets propagate through mirror expansion so
  reflected copies follow the source when it moves. Expanded copies
  (`<id>#<n>`) advertise `Movable`, `Lockable`, `Highlightable`, and
  `ToggleVisibility` capabilities; dragging shifts the mirror metadata's
  `place:` so the reflection tracks the new position. Hovering an
  expanded mirror copy draws the mirror axis as a dashed guide line
  (vertical for `axis: x`, horizontal for `axis: y`).
- **Half-grid snapping for figure placement.** Figure `place:` and
  WebView drag output now snap to 1.27 mm half-grid steps, written
  back as 0.5-step full-grid units (e.g. `place: (2.5, 1)`). Figure
  grammar coordinates accept floats so authors can hand-write
  half-grid positions.
- **`aelm.zoomToFit` command** centres and scales the WebView so the
  whole circuit fits with a 10% margin. Available from the command
  palette, the editor title-bar (screen-full icon), the canvas
  overlay button, and the `Ctrl+0` / `Cmd+0` keybinding. Works across
  `circuit`, `block_diagram`, and `flow_chart` modules. Backed by a
  new `compute_world_bounds` helper in `aelm-render` that aggregates
  components, routed wires, notes, figures, and plots.
- **`aelm.resetZoom` command** restores the viewport to the default
  centre (0, 0) at 15 px/mm — the same state a freshly-opened editor
  starts in. Available from the command palette, the editor title-bar
  (zoom-out icon), the canvas overlay button, and the
  `Ctrl+Shift+0` / `Cmd+Shift+0` keybinding.
- **`get_circuit_bounds` WASM API** returns the world-space bbox of a
  laid-out module, consumed by the VSCode `zoomToFit` command and
  available to any other host (npm renderer, screenshot scripts).
- **PNG export via Canvas API.** `AELM: Export as PNG` now rasterizes
  the SVG through the WebView Canvas at 2× resolution instead of
  showing "not available". Default file name is derived from the
  active `.aelm` document.
- **`max_pixels` export option.** `ExportConfig` accepts a
  `max_pixels` cap (default 8910 = A2 landscape at 15 px/mm) to
  prevent oversized SVG/PNG output on large diagrams.
- **Net-tap per-tap symbol override.** Individual taps can now pick a
  different flag glyph from the net default via
  `G2: net GND { symbol: gnd_triangle }`, enabling mixed ground symbols
  (e.g. signal vs chassis ground) on the same electrical net.
- **`label_only: true` nets.** Nets declared with `label_only: true`
  render taps as text-only labels with no flag glyph, useful for signal
  nets like SDA/SCL that join distant pins by label only.
- **Auto-migration of legacy flag instances.** `GND1: GND` / `VCC1: PWR`
  style stdlib flag instances are automatically migrated into net-taps at
  render time, so all instances sharing an inferred net name display a
  unified label instead of per-instance IDs.
- **Bare net-ref nearest-tap routing.** `-> GND` in connections now
  resolves to the nearest physical tap by Manhattan distance, producing
  correct point-to-point routing instead of ambiguous net-wide connections.
- **Net-tap label position offset.** New body entry
  `label_offset: (dx, dy)` shifts the rendered label by `dx` / `dy` grid
  units from the default anchor, allowing authors to nudge labels off the
  wire they connect to.
- **Three-direction label text rotation for label-only taps.** When a
  label-only tap is rotated 90° / 180° / 270°, the text itself rotates to
  follow the wire while never appearing upside-down (0° / -90° / +90°).
- **Interactive net-tap label drag.** The WebView emits a separate
  draggable handle on the label so users can reposition it
  independently of the flag glyph. Drags snap to half-pitch (0.5 grid)
  and the result is written back to the source as `label_offset:`. The
  R key on the label rotates the underlying tap.

### Fixed

- **Figure bbox offset pitch matches render.** Interactive hit-test
  boxes on figures with a `place:` offset now line up with the drawn
  geometry — they previously used a different pitch from the renderer,
  making offset figures hard to click.
- **Mirror axis reference line direction.** Hovering an expanded mirror
  copy now draws a *vertical* dashed line for `axis: x` (the line the
  reflection mirrors across) and a *horizontal* line for `axis: y`. The
  previous build drew them swapped.
- **Figure-grammar accepts float coordinates** (e.g. `place: (2.5, 1)`)
  so half-grid placements can be hand-written without the parser
  rejecting the source.
- **CSV plot traces now render in the WebView.** Files with
  `plots { source: "..." }` but no `use` statements triggered an
  early-return in `resolveImports`, causing the pipeline to skip
  `parse_with_imports_v2` and lose the CSV file map. The axis frame
  rendered but the waveform polyline was missing.
- **SVG / PNG exports include CSV plot traces.** The `exportSvg`
  path used `parse()` instead of `parse_with_imports_v2()`, so CSV
  data never reached the renderer. Imports are now resolved before
  export.
- **PNG export no longer times out on large diagrams.** Canvas
  dimensions are capped at 8192 px per axis (scaled proportionally)
  and the rasterization timeout is increased from 10 s to 30 s.

### Changed

- **Examples and tips cleaned up.** Removed unnecessary `use` and
  dummy `Resistor` instances from plot-only / figure-only files.
  Aligned `aelm-version` headers and library metadata to 0.4.2.
  Added gallery files for parametric curves and plot samples.
- **Marketplace preview flag removed.** The extension is no longer
  marked as "Preview" on the VS Code Marketplace.

## [0.4.1] - 2026-05-15

### Added

- **`flow_node` / `block` label rendering inside the node body.** When
  `flow_node(..., label: "X")` or `block(..., label: "X")` is declared,
  the renderer now draws `"X"` inside the shape instead of the instance
  identifier. ASCII and multibyte (Japanese / CJK) labels survive
  verbatim through the parser → IR → render → SVG/Canvas pipeline. The
  identifier is still used for `flow { A -> B }` references and DRC
  messages — only the *drawn* text changes. Long labels can still
  overflow the fixed bbox; auto-fit and multi-line wrapping are tracked
  as separate follow-ups.
- **`border_radius` for `figure_rect` + `figure { }` style cascade.**
  `figure_rect` now accepts an inline `style { border_radius: <value>; }` (in mm
  or as a bare number) that rounds all four corners via SVG `rx`/`ry` and a
  manual arc path on Canvas. An external `.astyle` file can set defaults for every
  figure in the diagram using the new `figure { }` pseudo-element:
  ```astyle
  figure {
      stroke_color: #004488;
      border_radius: 1.5mm;
  }
  ```
  Inline `style {}` overrides the sheet, backward-compatible (absent/zero = sharp
  corners, no rx/ry emitted).
- **`polygon`/`polyline` CSV row-delimiter shorthand.** `points:`
  now accepts bare `x, y` pairs separated by newlines (no parentheses
  required), mirroring the `samples:` shorthand in `plots {}`. Both
  forms are interchangeable and can be mixed in the same list.
- **Figure polygons + vertex handles.** Three new primitives —
  `triangle place: (x,y) size: (w,h)`, `polygon place: ... points:
  [(dx,dy), ...]`, and `polyline from: ... points: [(dx,dy), ...]` —
  join the seven Phase 2 shapes in the `figures {}` block. Polygons
  and polylines store vertices as offsets from the anchor, so a
  drag-to-move shifts the anchor only and the vertex list stays
  byte-identical. New `apply_figure_vertex_move(source, figure_id,
  vertex_index, new_x, new_y)` WASM API rewrites a single vertex
  in `points: [...]`; the WebView surfaces one drag handle per vertex
  (`InteractiveKind::FigureVertex`, ids `figure:<fid>:v<idx>`) and
  draws them on top of every overlay so they pick up the click first.
  `FigureStyle` gains `stroke_dash`, `stroke_cap`, and `stroke_join`;
  the renderer now builds every figure stroke through one
  `figure_stroke_style()` helper so a dashed rect / dotted circle /
  rounded-cap arc all work the same way. New diagnostic `E_FIG_005`
  rejects polygons with fewer than two points and polylines with no
  points.
- **Figure interactivity.** The `figures {}` block now lights up the
  same WebView gestures notes already support: click selection with
  source navigation, drag-to-reposition (snapped to grid; rewrites
  `place:` / `from:` / `to:` / `center:` together so a `line` figure
  shifts both endpoints in one call), `R` for 90° rotation, `L` for
  lock-level toggle, `V` for visibility toggle, `Del` for deletion, and
  a right-click menu with all of the above plus a figure-only "Toggle
  Interactive" entry. New IR fields `visible` / `lock_level` /
  `rotation` / `interactive` join the existing `z:` and `style {}`,
  with the same defaults (visible/interactive: true, no lock, no rot).
- New WASM bindings: `apply_figure_move` / `apply_figure_rotate` /
  `apply_figure_lock` / `apply_figure_visibility` /
  `apply_figure_interactive` / `apply_figure_delete` /
  `get_figure_hint_value`, mirroring the note / plot reverse-sync API
  shape.
- New IR helpers: `figure_world_extents_indexed` (aelm-render) and
  `build_figure_items` (aelm-render-interactive). The WASM
  `interactive_items` projection now extends figure items so the
  WebView actually sees them.

### Changed

- The renderer honours `visible: false` on figures by suppressing the
  geometry. The InteractiveItem projection still emits a small marker
  bbox at the figure's anchor so authors can flip visibility back on.

### Fixed

- **SVG / PNG exports no longer clip notes and figures** anchored
  outside the component bbox. `aelm-wasm`'s previous
  `compute_bounds_from_layout` ignored wires / notes / figures; it now
  shares the unified `compute_world_bounds` implementation with the
  CLI exporter.
- **SVG export renders at readable size.** `width` / `height`
  attributes now use 15 px/mm instead of mm units, so exported SVGs
  display at a practical size in browsers and Markdown previews.
- **SVG / PNG save dialog pre-fills the file name** from the active
  `.aelm` document (e.g. `amplifier.aelm` → `amplifier.svg`).
- **Triangle vertex handle aligned with apex on odd widths (#202).**
  Triangles with odd `size` widths (e.g. `triangle size: (3, 2)`) place
  their apex at a half-pitch position, but the interactive handle was
  computed with integer division (`w / 2`) and landed one half-pitch
  to the left of the drawn vertex. The vertex-offset helper now uses
  `f64` arithmetic so the handle bbox sits dead-centre on the apex,
  matching where the apex is actually rendered.

## [0.4.0] - 2026-05-09

### Added

- **Plot annotation layer (`plots {}`)**. Schematics can now carry data
  plots inline. Three trace sources are supported: function expressions
  (`y = sin(2*pi*1000*x)`) evaluated by a small Pratt parser, CSV files
  (`source: "data/scope.csv"` with named or indexed columns), and inline
  sample arrays (`samples: [(x, y), ...]`). Features: dual Y axis
  (`y2: { ... }` + per-trace `y2: true`), legend with auto-cycling 6-color
  palette, axis labels with optional display `scale:` factor, dashed
  grid lines per axis, and LTTB decimation (default 2000 points; 100k-row
  CSV captures stay snappy). Plot data is evaluated once per layout
  artifact so pan / zoom never re-runs the math layer or re-parses CSV.
  Diagnostics: `E_PLOT_001` (duplicate id), `E_PLOT_RANGE` (missing
  `x.range`), `E_PLOT_003` (unknown pin anchor), `E_PLOT_004` (bad
  expression). New WASM API `list_plots(ir, files)` reports per-plot
  metadata including the post-decimation point count. See
  `examples/plot-showcase.aelm`, `examples/csv-plot.aelm`, and the
  [DSL Plot wiki page](https://github.com/alphaelements/aelm/wiki/en-DSL-Plot).
- **Plot CSV traces in WebView** (#192 follow-up). The WASM render
  pipeline now threads a `plot_files` map alongside the layout result,
  so `source: "data/scope.csv"` traces render in the VSCode canvas
  exactly as they do in `aelm export-svg`. The VSCode extension scans
  the active document for `source:` paths and reads them off disk
  next to the parser's existing `use`-statement file map.
- **Plot inline + external style** (#192 follow-up). Plots cascade
  three style layers: engine defaults → external `plot { ... }`
  pseudo-element from `.astyle` → inline `style { ... }` block on the
  plot itself. New inline keys: `border_width`, `grid_color`,
  `text_color`. The astyle pseudo-element reuses the standard
  `fill_color` / `color` / `width` / `sub_color` / `font_color` /
  `font_size` properties.
- **Plot interactivity** (#192 follow-up). Plots are now movable and
  lockable from the VSCode WebView. Drag rewrites `place:`, the right-
  click Lock Level menu writes `lock:` inside the plot block body. New
  WASM APIs: `apply_plot_move`, `apply_plot_lock`. Rotation and mirror
  remain disabled — plot frames are axis-aligned. Implementation
  follows the new `add-interactive-element` skill that codifies the
  Note (#189) interactive pattern as a reusable recipe.
- **Plot samples raw block form** (#192 follow-up). `samples: [...]`
  now also accepts CSV-style bare `x, y` rows separated by newlines,
  alongside the original `(x, y)` paren form. Both forms can be mixed
  inside the same block, so authors can paste captured data without
  reformatting it.

- **Annotation layer**. Schematics can now carry text annotations and
  decoration shapes:
  - `notes { N1: note "..." }` blocks, plus inline `R1: ... note: "..."`
    on instances and `-> ... note: "..."` on connections. Block-form
    notes accept `place:` (absolute, pin-relative, or component-
    relative), `rot:`, `lock:`, `visible:`, and an inline `style { }`
    block that controls font_size, fill, font_weight, font_style,
    background, and per-line text_align. Multi-line bodies use a raw
    bracket form `note [ ... ]` — each source line becomes one
    rendered row. The renderer draws each note as a sticky-note memo
    card with a folded top-right corner and a theme-aware palette
    (light pale-yellow / dark deep-slate); `style { background: "none"; }`
    opts out of the card so text floats on the schematic. Hidden
    notes (`visible: false`) emit a small folded-page placeholder
    icon at the anchor.
  - `figures { ... }` block carrying decoration shapes: line, rect,
    circle, ellipse, arc, arrow, and text. Coordinates are integer
    grid cells with absolute or pin-relative anchors. Inline
    `style { stroke_color; stroke_width; fill; font_size; ... }`
    cascades over engine defaults; numeric `z:` controls stacking
    order. DRC and routing ignore the block. See
    `examples/figure-showcase.aelm`.

  Notes are interactive on the VSCode canvas with the same gesture
  set as part / module instances: drag to reposition, `R` rotates,
  `L` toggles lock, `Del` deletes, `V` toggles visibility, and right-
  click opens a Rotate / Visibility / Lock Level / Delete menu. The
  card, dog-ear, and glyphs rotate together; `lock:` blocks the drag
  write-back. New stylesheet `note { ... }` pseudo-element + `aelm
  apply-note-{move,rotate,lock,delete,toggle-visibility}` CLI
  subcommands. See `examples/note-showcase.aelm` and the
  [DSL Notes wiki page](https://github.com/alphaelements/aelm/wiki/en-DSL-Notes).

- **Inline math layer (`$...$`)**. Text inside a note body bracketed
  by `$ ... $` is now typeset as math instead of rendered verbatim.
  The new `aelm-math` crate ships a build-time glyph catalogue
  extracted from the SIL OFL-1.1 KaTeX TrueType fonts (italic Latin
  variables, upright digits / operators / brackets / punctuation,
  full Greek upper + lower with variants, ~50 relations and binary
  operators, big operators with stacked / right-side limits, blackboard-
  bold, and Caligraphic capitals — 393 glyphs at ~672 KB of Rust
  source). The schematic backend tessellates each glyph into a
  `RenderCommand::FilledPath` (new variant) — SVG emits a `<path>`
  with `fill-rule="evenodd"`, the wasm Canvas backend uses
  `Path2D` + `fill('evenodd')` via `CanvasWindingRule::Evenodd`, and
  the native PNG backend uses `tiny_skia::FillRule::EvenOdd`, so
  counters punch real holes consistently across all three render
  surfaces. Supported
  constructs: fractions, square roots, scripts, big operators with
  limits, absolute value, matrices (`pmatrix` / `bmatrix` / `vmatrix`
  / `Vmatrix` / `matrix`), implicit multiplication, and ~80 LaTeX
  command aliases. Note bbox + card geometry use the math layout's
  measured ascent / descent so fractions / sums / exponents stay
  enclosed by the viewBox. See `examples/math-showcase.aelm` and the
  [DSL Math wiki page](https://github.com/alphaelements/aelm/wiki/en-DSL-Math).
  OFL-1.1 attribution is mirrored in `THIRD_PARTY_NOTICES.md`,
  `vscode-extension/THIRD_PARTY_NOTICES.md`, and
  `web/renderer/THIRD_PARTY_NOTICES.md`.

### Fixed

- **Net-tap instances accepted as annotation anchors**. `notes {}`,
  `figures {}`, and `plots {}` placement (`place: G1.pin(...)`) now
  correctly resolve net-tap instances (`V1: net VCC`, `G1: net GND`).
  Previously they emitted spurious `E_NOTE_003` / `E_FIG_003` /
  `E_PLOT_003` errors.
- **Multiline note drag does not inject spurious `place:`**. Dragging a
  multiline `note [ ... ]` that contains a blank line no longer inserts
  a `place:` directive inside the bracket body. Both `locate_block_note`
  and `update_note_place_line` now track `[ ]` bracket depth.
- **Plot CSV WebView render** (#192). VSCode WebView no longer renders
  CSV-source plots as empty polylines. The fix routes
  `parse_with_imports*` file content through the layout response into
  the render pipeline so CSV bytes reach `evaluate_plots` regardless
  of which entry point (`render` / `export_svg` / `render_to_svg`)
  the host calls.
- **Math — spacing commands** (`\,`, `\;`, `\:`, `\!`, `\quad`,
  `\qquad`) now insert the correct amount of horizontal space instead
  of being silently ignored.
- **Math — relation padding**. Binary relations (`=`, `\le`, `\ge`,
  `\approx`, …) now carry 0.15 em padding on each side, matching
  LaTeX thin-space convention.
- **Math — fraction bar alignment**. The vinculum is drawn at the
  math axis (half x-height above the baseline) with proper clearance
  above numerator / below denominator; nested fractions no longer
  drift from the axis.
- **Math — mixed text + math baseline**. Text runs and math fences
  on the same note line now share the alphabetic baseline instead of
  each segment snapping to its own vertical origin.
- **Math — sqrt sizing**. Square roots now use continuous KaTeX/RaTeX-
  style scaling with a glyph-aware size cache, producing tighter fits
  on nested radicals.
- **Math — auto-sized delimiters**. Parentheses, brackets, and bars
  on matrices and absolute-value fences scale to the content height
  using ReX-style math-axis centering.
- **Math — VRule bar height**. Absolute-value bars now span only the
  actual content ascent/descent instead of forcing axis-symmetric
  height, so `|\frac{1}{\frac{2}{3}}|` no longer extends the top bar
  beyond the numerator.
- **Math — integral italic correction**. `\int` and friends apply an
  italic correction to prevent the upper limit from colliding with the
  integral sign's top curve.

### Changed

- **Math — performance**. `FilledPath` render commands are replaced by
  `MathGlyph` references with cached tessellation, eliminating
  redundant outline expansion on every render frame.

### Internal

- **Stdlib SVG snapshot regression suite**. New
  `examples/stdlib-gallery.aelm` (21 stdlib parts on one
  deterministic page) plus `aelm-render` snapshot tests under
  `crates/aelm-render/tests/snapshots/`. Pin position, label anchor,
  and viewBox regressions surface as a CI-visible diff. Update
  intentional changes with `INSTA_UPDATE=always cargo test -p
  aelm-render --test snapshot`. See `wiki/Reference/Dev-Environment.md`.

## [0.3.4] - 2026-05-06

### Fixed

- **CI — `build-wasm` now runs `scripts/build-wasm.sh`** (wasm-bindgen +
  wasm-opt) instead of bare `cargo build`. The previous job only produced
  the raw `.wasm` binary; webpack's `CopyPlugin` silently skipped the
  missing `wasm/` directory (`noErrorOnMissing: true`), so every published
  `.vsix` shipped without the WASM JS-glue files.
- **CI — `build-vsix` now compiles and bundles `aelm-lsp`** before
  packaging. The LSP server binary was never built in CI, so the installed
  extension always failed to start with `ENOENT` on Linux / WSL
  ([#5](https://github.com/alphaelements/aelm/issues/5)).

### Changed

- **Public repo (`aelm/`) relicensed to MIT** with a User-Created Works
  clause clarifying that `.aelm` / `.alib` files and their generated
  outputs are owned by their respective authors.
- **Public `aelm/` README** rewritten with logo, Marketplace badge,
  VSCode preview screenshot, and tables for examples and tips.

## [0.3.3] - 2026-05-05

### Fixed

- **CI — `test` job now refreshes the `aelm.wiki` submodule** before
  running `cargo test --all`. The shell-executor runner reuses its
  workspace across jobs, so a stale wiki checkout from a prior tag
  pipeline could leave the `feature_catalog_drift` integration test
  reading an outdated `Language constructs` table and panicking with
  *"no matching row in `aelm.wiki/en-Feature-Versions.md`"* even when
  the parent repo's submodule pointer was correct. The job now sets
  `GIT_SUBMODULE_STRATEGY: recursive` and explicitly runs `git
  submodule sync --recursive` + `git submodule update --init
  --recursive --force aelm.wiki` so every test run sees the SHA
  recorded in the current commit. Root-caused on the v0.3.2 tag
  pipeline (#217) where this masquerade prevented the release jobs
  from ever starting (no Marketplace publish, no GitHub release).
  v0.3.3 is functionally identical to v0.3.2 from a user perspective —
  the bump exists solely to actually ship the v0.3.2 changes through
  the now-fixed pipeline.

## [0.3.2] - 2026-05-05

### Added

#### DSL & language

- **Sigil supply names** — net names in `nets {}` and `<id>: net N`
  taps may now begin with `+` or `-`, so authors can declare rails by
  their schematic-conventional names (`+5V`, `+3V3`, `-12V`). The
  sigil is part of the name and is preserved verbatim through parse,
  IR, layout, and the rendered label. Existing identifier rules
  still apply elsewhere — pin / instance / part names are unchanged.

- **Net taps** (#187) — `<id>: net <NetName>` instances inside the
  existing `instances {}` block let one declared net carry as many
  visual flag taps as the schematic needs, all sharing the *net name*
  on screen. Eliminates the `GND1` / `GND2` / `GND3` instance-id label
  pollution that pre-0.3.1 schematics inherited from forcing a unique
  identifier per power / GND symbol position. The new `nets { N: type
  { symbol: <template>, label_only: <bool> } }` body chooses the tap's
  symbol (defaults: `gnd_flag` for ground, `power_flag` for power).
  Taps render through the regular layout / routing / rendering
  pipeline and inherit the same `place: / rot: / mirror: / lock: /
  style {} / #G1` astyle semantics as any other instance.

#### Stdlib & symbols

- **DMM (Digital Multimeter)** — new `dmm` builtin symbol plus
  `part DMM { hi: passive @1; lo: passive @2 }` in
  `measurement.alib`. Front-panel rectangular instrument with an LCD
  readout and `+` / `−` jack labels — distinct from the textbook
  circle-with-V `Voltmeter` so tutorials and tips can draw a real
  bench-top instrument.

#### Rendering

- **Component values rendered next to the reference designator** —
  instances declared with `value:` (e.g. `Resistor(value: 1k)`,
  `Capacitor(value: 1.6n)`, `VAC(amplitude: 100m, frequency: 1k)`)
  now show that primary param as a second text block on the
  schematic, point-symmetric to the reference designator across the
  symbol body center. Picks `value` first, falling back to the first
  declared param, so single-param sources like `VDC(voltage: 5)` and
  multi-param sources like `VAC(...)` both display the most-defining
  quantity.

#### DRC

- **`W_NET_TAP_ORPHAN`** (#187) — flags a `<id>: net X` tap with no
  incoming connection on either `<id>.pin` or the bare net name `X`.
- **`W_NET_UNUSED`** (#187) — flags a `nets { X: ... }` declaration
  with no taps and no pin references.
- **`E_NET_TAP_UNKNOWN_NET`** (#187) — error when a tap references a
  net not declared in the surrounding `nets {}` block.

### Fixed

- **Routing wire-overlap demoted from Error to Warning** — rotating
  / mirroring a multi-pin connector can leave the Steiner-tree router
  with no overlap-free path on tightly packed schematics. The
  diagnostic now emits a Warning so the canvas still renders, with
  the user free to disambiguate via `via:` waypoints.
- **Pin-relative placement now waits for the anchor instance to
  resolve** — `place: <other>.pin(dx, dy)` no longer reads the
  force-layout seed of an unresolved anchor, so chained placements
  like `R1: place: V1.pin(0, 3)` land at the author's coordinates
  regardless of declaration order.
- **CST lookup uses exact-name match** — `find_node_by_kind_and_name`
  now requires the search name at a definition position
  (`<name>:` or `<keyword> <name>`), not anywhere as a substring.
  Prevents the case where dragging a multi-unit IC sub-instance
  silently moved a sibling whose `place:` anchor mentioned the same
  token (e.g. `Cb1: place: U1B.inp_b(...)` masquerading as a `U1B`
  declaration).
- **Reverse sync tolerates aligned whitespace around `->` / `==`** —
  author-aligned lines like `R1.p1   -> R2.p2` now match for
  duplicate-add / delete / waypoint-update, and the writer preserves
  the alignment when rewriting.
- **Component label fallback for R90 / R270** — text anchor flips
  to `start` / `end` so glyphs extend away from a rotated body's
  outline instead of crowding it; the point-symmetric value emit
  picks up the flipped anchor too.
- **DRC supply-pin model unified across power and ground** (#187) —
  `DRC-E003` removed; `DRC-E002` now covers both supply directions.
  Net-tap presence suppresses `W_NET_001` / `W_NET_002` on supply
  nets, since the tap is the visible connection.

## [0.3.1] - 2026-05-03

Republish of the v0.3.0 release. The npm `@alphaelements/aelm-renderer@0.3.0`
package was published from an older snapshot before the v0.3.0 tag was cut,
so its contents diverged from the VS Code Marketplace and GitHub Release
artifacts that carry the correct v0.3.0 toolchain. npm's 72-hour unpublish
window had already closed, so this release re-cuts the same toolchain under
v0.3.1 to put a consistent build on every distribution channel. No
functional changes since v0.3.0 — see [0.3.0] below.

## [0.3.0] - 2026-05-03

The Cargo workspace, VSCode extension, and `@alphaelements/aelm-renderer`
move together to 0.3.0. Manifests were bumped earlier (chore(release)
on 2026-04-27); the tag was held pending the changelog catch-up
captured in this section. Per-store changelogs
([`vscode-extension/CHANGELOG.md`](./vscode-extension/CHANGELOG.md),
[`web/renderer/CHANGELOG.md`](./web/renderer/CHANGELOG.md)) expand on
the user-facing impact.

### Added

#### DSL & language

- **Per-instance pin name override** (#182):
  `J1: Connector4 pins: { pin_1: vcc, pin_2: gnd, pin_3: tx, pin_4: rx }`
  renders semantic labels inside the symbol body, auto-widens the body
  to fit, and resolves both alias (`J1.vcc`) and canonical pad
  (`J1.pin_1`) names in `connections { ... }`.
- **Per-instance pin label visibility** (#183): `show_pin_labels: true|false`
  on an instance overrides the template's static `show_label`.
- **`nc:` no-connect hint** (#186): `nc: all` / `nc: [pin1, pin2]`
  suppresses DRC-E001 for the targeted pins. DRC-E001 itself is now a
  Warning (was Error) so unintentional unconnected pins still surface
  but no longer fail builds.
- **`# aelm-version:` semver header** (#175): replaces the legacy
  `# aelm-syntax: 1` integer header. The parser checks it on every
  file; missing/unsupported headers are now Errors (#180).
- **`Feature` enum + `introduced_in()` catalog** (#175 / #180): every
  DSL construct carries a "version-in-which-it-appeared" record, used
  to gate features against the file's declared `# aelm-version:`.

#### Renderer / canvas

- **NC mark rendering** (#186): ✗ symbol drawn at the stub tip of every
  pin marked `nc:` that has no wire attached. New `RenderCommand::NoConnect`
  with both SVG and Canvas backend support.
- **Connector body-size parity fix**: layout resolves symbols via part
  name (matching the render path), so connector bodies and NC marks
  agree on geometry.
- **Perpendicular pin labels** rotate correctly on left/right edges so
  long names always read outward and never cross the body.
- **`AntennaMonopole` / `PowerArrow` label anchors** no longer drift
  from the symbol at non-default rotations.

#### CLI

- **`aelm render`** (#174 / #131) — unified subcommand replacing
  `export-svg` (kept as a thin alias).
- **`aelm render --format png`** (#174) — PNG output via the new
  `PngBackend`. `--embed-font <path>` produces self-contained PNGs.
- **`aelm migrate`** (#175) — adds `# aelm-version:` headers to legacy
  files in-place.
- **`aelm check --strict-feature-version`** (#180) — fails when a file
  uses a feature not yet introduced in its declared version.

#### Editor / LSP

- **DRC integration into the webview pipeline** (#185): DRC runs inside
  `runPipeline()`, surfacing design-rule diagnostics in Problems.
- **Context-aware completions**: `nc:` pin lists (#186),
  `show_pin_labels: true|false` (#183), `# aelm-version:` diagnostics
  surfaced in editor and webview (#180).

#### Renderer npm package (`@alphaelements/aelm-renderer`)

- **Initial public release as a separate npm package** (#174 / #129 /
  #130): `renderToSvg` / `renderToCanvas` one-shot APIs, plus
  cached `buildLayout` / `renderLayoutToCanvas` for hot-path pan/zoom
  (BD-Pipeline-Layering). Built from the same Rust workspace as the
  VSCode extension via `cargo build … --no-default-features --features
  embedded-stdlib` (MIT bundle).
- Webview now routes through the unified WASM `CanvasBackend`; the
  legacy JS canvas-bridge dispatcher is removed (#174).

#### Stdlib

- **Phase 4.5 stdlib expansion** (#149-#151): bundled stdlib provides
  ready-to-use parts for every builtin symbol (97 templates), plus
  matching `examples/*-gallery.aelm` showcase files.

### Changed

- Distribution terminology consolidated to **"MIT bundle"** throughout
  code comments, specs, and renderer package metadata. The workspace
  remains Open Core — Rust sources are Proprietary; only the published
  binary is MIT-licensed.
- `aelm-render-interactive` carved out of `aelm-render` so the core
  renderer crate stays pipeline-only (#174 P5.5).
- `aelm export-svg` and `aelm export-png` are now thin aliases for
  `aelm render` / `aelm render --format png`.

### Fixed

- WASM OSS build: `cfg_attr` allow attributes now carry the required
  `reason` field (#178).
- SVG output: `<svg>` root carries explicit `width` / `height`;
  zero-length pin stubs are skipped; `StrokeStyle::solid` / `::dashed`
  default to round caps for SVG/Canvas parity (#174).
- CLI `aelm render` and WASM `render_to_svg` exclude the background
  grid by default (#174).
- VSCode F5: WASM now builds before webpack so the first launch picks
  up renderer-side changes.

### Internal

- **Public API surface gates** (#175 prep, six layers):
  - Layer 1: `cargo-semver-checks` pre-push gate for publishable Rust
    crates.
  - Layer 2: committed `web/renderer/api-snapshot.d.ts` + drift gate
    for the WASM TS surface.
  - Layer 3: `tests/cli-snapshots/*-help.txt` snapshots for every
    `aelm` subcommand.
  - Layer 4: `tests/conformance/syntax-v1/` frozen corpus the parser
    must accept across releases.
  - Layer 5: built-in symbol snapshot tests covering all 97 templates.
- **Lefthook gates added**:
  - `version-sync` (manifest drift across the three lockstep manifests).
  - `renderer-changelog` (any change to `aelm-ir` / `aelm-parser` /
    `aelm-symbol` / `aelm-render` / `aelm-wasm` requires a
    `web/renderer/CHANGELOG.md` entry, with `Renderer-Impact: none`
    trailer as the explicit escape hatch).
  - `feature-version-consistency` (#180): every DSL `Feature` variant
    must have an `introduced_in` entry.
- **CI**:
  - `verify-tag-matches-version` checks the renderer manifest in
    addition to Cargo + extension.
  - `Feature::introduced_in()` is gated against the latest published
    tag so a feature can never claim an unreleased version.
  - `binaryen` (wasm-opt) installed in the renderer build job for size
    optimization on tagged releases.
  - n8n webhook notification on successful marketplace publish.
- **`knope` integration** for Conventional-Commits-driven release notes
  (`knope.toml`); root `CHANGELOG.md` is the authoritative target,
  per-store CHANGELOGs remain hand-maintained.
- **Cargo workspace + extension + renderer manifests bumped to 0.3.0**
  (`chore(release)`); tag pending.

## [0.2.1] - 2026-04-27

This is the first release in which the renderer npm package is part of
the toolchain lockstep. The Cargo workspace, the VSCode extension, and
`@alphaelements/aelm-renderer` now share one MAJOR.MINOR.PATCH and are
bumped together by `scripts/release.sh`.

### Added

- `@alphaelements/aelm-renderer@0.2.1` joins the toolchain (renamed
  from `@aelm/renderer`; the `aelm` npm scope is unavailable due to
  typosquat-prevention against the existing `elm` package).
- Aelm Compatibility Matrix (`en-Compatibility` / `ja-Compatibility`)
  documenting which versions of the four artifacts ship together.
- DSL syntax versioning: `# aelm-syntax: 1` header is now the contract
  for `.aelm` and `.alib` files; the parser checks it and `aelm
  migrate <file>` adds it to legacy files.
- Public API surface verification — `cargo-semver-checks` for the
  publishable Rust crates, a committed
  `web/renderer/api-snapshot.d.ts` for the WASM TS surface, and
  `tests/cli-snapshots/*-help.txt` for every `aelm` subcommand.
- Built-in symbol library snapshot tests
  (`crates/aelm-symbol/tests/builtin_snapshots.rs` covers all 38
  templates) so any change to pin layout / dimensions / electrical
  defaults must be acknowledged in the CHANGELOG.
- Conformance corpus at `tests/conformance/syntax-v1/` — a frozen set
  of `.aelm` fixtures every release build must parse and render.

### Changed

- `scripts/release.sh` and CI `verify-tag-matches-version` now operate
  on three manifests instead of two; the renderer cannot drift.
- Distribution terminology: "OSS bundle" replaced by "MIT bundle"
  throughout code comments and specs. Aelm follows Open Core — Rust
  sources are Proprietary, only the published binary is MIT-licensed.

### Internal

- New lefthook pre-push gates: `version-sync` (manifest drift) and
  `renderer-changelog` (renderer-relevant crate changes require a
  CHANGELOG entry, with a `Renderer-Impact: none` trailer escape).
- `knope` integration for automated release-note generation from
  Conventional Commits; `knope.toml` at repo root defines the
  package-wide workflow.
- New spec: [`wiki/Specification/BD-Versioning.md`](./wiki/Specification/BD-Versioning.md)
  records the lockstep policy, the six compatibility layers, and how
  each is verified.

[Unreleased]: https://github.com/alphaelements/aelm/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/alphaelements/aelm/releases/tag/v0.5.0
[0.4.2]: https://github.com/alphaelements/aelm/releases/tag/v0.4.2
[0.4.1]: https://github.com/alphaelements/aelm/releases/tag/v0.4.1
[0.4.0]: https://github.com/alphaelements/aelm/releases/tag/v0.4.0
[0.3.4]: https://github.com/alphaelements/aelm/releases/tag/v0.3.4
[0.3.3]: https://github.com/alphaelements/aelm/releases/tag/v0.3.3
[0.3.2]: https://github.com/alphaelements/aelm/releases/tag/v0.3.2
[0.3.1]: https://github.com/alphaelements/aelm/releases/tag/v0.3.1
[0.3.0]: https://github.com/alphaelements/aelm/releases/tag/v0.3.0
[0.2.1]: https://github.com/alphaelements/aelm/releases/tag/v0.2.1
