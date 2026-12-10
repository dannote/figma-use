# Command Reference

Complete list of all figma-use commands. For conceptual overview see [README.md](./README.md).

## Patch (Figma 126+)

```bash
figma-use patch                            # Patch Figma to allow --remote-debugging-port
```

## Init & Config

```bash
figma-use init                             # Create .figma-use.json with defaults
figma-use init --force                     # Overwrite existing config
figma-use init --preset strict             # Use strict lint preset
```

Config file `.figma-use.json`:

```json
{
  "lint": {
    "preset": "recommended"
  },
  "storybook": {
    "page": "Components",
    "out": "./stories",
    "matchIcons": true,
    "preferIcons": ["lucide", "tabler"],
    "iconThreshold": 0.85,
    "framework": "react"
  },
  "format": {
    "pretty": true,
    "semi": false,
    "singleQuote": true,
    "tabWidth": 2,
    "trailingComma": "none"
  }
}
```

CLI args override config values.

## Create

```bash
figma-use create frame --x 0 --y 0 --width 400 --height 300 --fill "#FFF" --radius 12 --layout VERTICAL --gap 16
figma-use create rect --x 0 --y 0 --width 100 --height 50 --fill "#FF0000" --radius 8
figma-use create ellipse --x 0 --y 0 --width 80 --height 80 --fill "#00FF00"
figma-use create text --x 0 --y 0 --text "Hello" --font-size 24 --fill "#000"
figma-use create line --x 0 --y 0 --length 100 --stroke "#000"
figma-use create polygon --x 0 --y 0 --size 100 --sides 6 --fill "#0000FF"
figma-use create star --x 0 --y 0 --size 100 --points 5 --inner-ratio 0.4 --fill "#FFD700"
figma-use create vector --x 0 --y 0 --path "M 0 0 L 100 50 L 0 100 Z" --fill "#F00"
figma-use create component --x 0 --y 0 --width 200 --height 100
figma-use create instance --component <id> --x 0 --y 0
figma-use create section --name "Section" --x 0 --y 0 --width 600 --height 400
figma-use create page "Page Name"
figma-use create slice --x 0 --y 0 --width 100 --height 100
figma-use create icon mdi:home --size 24 --color "#000"
figma-use create icon lucide:star --size 48 --component  # as Figma component
```

Shape/node create commands require `--x` and `--y`, and support `--parent <id>`, `--name "Name"`.

Color options (`--fill`, `--stroke`, `--color`) accept hex (`#RGB`, `#RRGGBB`, `#RRGGBBAA`) or variable references (`var:Colors/Primary`, `$Colors/Primary`).

## Set (Modify)

```bash
figma-use set fill <id> "#FF0000"
figma-use set fill <id> "var:Colors/Primary"
figma-use set stroke <id> "#000" --weight 2
figma-use set stroke-align <id> INSIDE|CENTER|OUTSIDE
figma-use set radius <id> --radius 12
figma-use set radius <id> --top-left 8 --top-right 8 --bottom-left 0 --bottom-right 0
figma-use set opacity <id> 0.5
figma-use set rotation <id> --angle 45
figma-use set visible <id> true|false
figma-use set locked <id> true|false
figma-use set text <id> "New text"
figma-use set text-resize <id> none|height|width-and-height|truncate
figma-use set font <id> --family "Inter" --style "Bold" --size 20
figma-use set font-range <id> --start 0 --end 5 --style Bold --color "#FF0000"
figma-use set effect <id> --type DROP_SHADOW --radius 10 --color "#00000040" --offset-x 0 --offset-y 4
figma-use set effect <id> --type LAYER_BLUR --radius 8
figma-use set layout <id> --mode VERTICAL|HORIZONTAL|NONE --gap 12 --padding 16
figma-use set layout <id> --mode GRID --cols "100px 1fr 100px" --rows "auto auto" --col-gap 16 --row-gap 12
figma-use set layout <id> --wrap --gap 8
figma-use set constraints <id> --horizontal LEFT|RIGHT|CENTER|SCALE --vertical TOP|BOTTOM|CENTER|SCALE
figma-use set blend <id> NORMAL|MULTIPLY|SCREEN|OVERLAY|...
figma-use set image <id> ./path/to/image.png
figma-use set props <id> --prop "Text=Hello" --prop "Visible=true"
figma-use set minmax <id> --min-width 100 --max-width 500
```

## Node Operations

```bash
figma-use node get <id>                    # Get node properties
figma-use node get <id> --json             # JSON output
figma-use node tree                        # Page structure as tree
figma-use node tree --depth 3              # Limit depth
figma-use node tree <id>                   # Tree from specific node
figma-use node children <id>               # List direct children
figma-use node ancestors <id>              # Get parent chain to root
figma-use node ancestors <id> --depth 5    # Limit ancestor depth
figma-use node bindings <id>               # Get variable bindings for fills/strokes
figma-use node bounds <id>                 # Position, size, center point
figma-use node delete <id> [id2] [id3...]
figma-use node clone <id> [id2...]          # Clone in same parent
figma-use node clone <id> --parent <pid>   # Clone to different parent
figma-use node replace-with <id> --target <source-id>  # Replace with node/component
echo '<Frame .../>' | figma-use node replace-with <id> --stdin  # Replace with JSX
figma-use node rename <id> "New Name"
figma-use node move <id> --x 100 --y 200
figma-use node resize <id> --width 300 --height 200
figma-use node set-parent <id> --parent <pid>
figma-use node to-component <id>           # Convert frame to component
figma-use node to-component "1:2 1:3 1:4"  # Multiple frames
```

## Query (XPath)

```bash
figma-use query "//FRAME"                              # All frames
figma-use query "//FRAME[@width < 300]"                # Frames narrower than 300px
figma-use query "//COMPONENT[starts-with(@name, 'Button')]"  # Name starts with
figma-use query "//FRAME[contains(@name, 'Card')]"     # Name contains
figma-use query "//SECTION/FRAME"                      # Direct children only
figma-use query "//SECTION//TEXT"                      # All descendants
figma-use query "//*[@cornerRadius > 0]"               # Any node with radius
figma-use query "//FRAME[@width > 100 and @width < 500]"  # Range
figma-use query "//TEXT[@characters = 'Submit']"       # Exact text content
figma-use query "//FRAME" --limit 10                   # Limit results
figma-use query "//FRAME" --select "id,name,width"     # Custom fields
figma-use query "//FRAME" --root "1:23"                # Search within node
```

Attributes: `name`, `width`, `height`, `x`, `y`, `cornerRadius`, `opacity`, `visible`, `characters`, `fontSize`, `layoutMode`, `itemSpacing`, `paddingTop/Right/Bottom/Left`, `strokeWeight`, `rotation`

## Find & Select

```bash
figma-use find --name "Button"             # Find by name (partial match)
figma-use find --type FRAME|TEXT|RECTANGLE|ELLIPSE|COMPONENT|INSTANCE|...
figma-use find --name "Icon" --type FRAME
figma-use selection get                    # Get selected nodes
figma-use selection set "1:2 1:3"          # Set selection by IDs
```

## Export

```bash
figma-use export node <id> --output design.png
figma-use export node <id> --output design.svg --format svg
figma-use export node <id> --output design.pdf --format pdf
figma-use export node <id> --scale 2       # 2x resolution
figma-use export selection --output sel.png
figma-use export screenshot --output viewport.png
```

## Export JSX

```bash
figma-use export jsx <id>                  # Formatted by default (uses config pretty: true)
figma-use export jsx <id> --pretty         # Formatted (uses config or oxfmt)
figma-use export jsx <id> --match-icons    # Match vectors to Iconify icons
figma-use export jsx <id> --match-icons --prefer-icons lucide,tabler
figma-use export jsx <id> --icon-threshold 0.9
figma-use export jsx <id> --name MyComponent
figma-use export jsx <id> --pretty --semi --tabs
```

Uses `.figma-use.json` for defaults (matchIcons, preferIcons, format settings).

## Export Storybook

```bash
figma-use export storybook                 # Uses config: page, out, matchIcons, etc.
figma-use export storybook --out ./stories
figma-use export storybook --page "Components"
figma-use export storybook --match-icons --prefer-icons bi,lucide
figma-use export storybook --framework vue
figma-use export storybook --no-fonts      # Skip fonts.css generation
```

Generates:

- `Component.tsx` — React/Vue component with props
- `Component.stories.tsx` — Storybook stories with args
- `fonts.css` — Google Fonts imports

Uses `.figma-use.json` for defaults.

## Export Fonts

```bash
figma-use export fonts                     # List fonts used on page
figma-use export fonts --css               # Output @font-face CSS
figma-use export fonts --google            # Google Fonts import URLs
figma-use export fonts --json              # JSON format
figma-use export fonts --out ./fonts.css   # Write to file
```

## Pages & Viewport

```bash
figma-use page current
figma-use page list
figma-use page set "Page Name"
figma-use page set <page-id>
figma-use page bounds                      # Bounding box of all page objects
figma-use viewport get
figma-use viewport set --x 100 --y 200 --zoom 1.5
figma-use viewport zoom-to-fit <id>
figma-use viewport zoom-to-fit "1:2 1:3 1:4"
```

## Variables & Collections

```bash
figma-use variable list
figma-use variable list --collection <id>
figma-use variable find "Text/Neutral"     # Search by name
figma-use variable find "Color" --type COLOR --limit 10
figma-use variable get <id>
figma-use variable create "Primary" --collection <id> --type COLOR --value "#3B82F6"
figma-use variable create "Spacing/MD" --collection <id> --type FLOAT --value 16
figma-use variable set <id> --value "#FF0000"
figma-use variable set <id> --value "#FF0000" --mode "Dark"
figma-use variable delete <id>
figma-use variable bind --node <node-id> --variable <var-id> --field fills

figma-use collection list
figma-use collection get <id>
figma-use collection create "Colors" --modes "Light,Dark"
figma-use collection delete <id>
```

## Styles

```bash
figma-use style list
figma-use style create-paint "Brand/Primary" --color "#E11D48"
figma-use style create-text "Heading/H1" --family "Inter" --size 32 --weight 700
figma-use style create-effect "Shadow/MD" --type DROP_SHADOW --radius 10 --color "#00000040"
```

## Vector Paths

```bash
figma-use path get <id>
figma-use path set <id> "M 0 0 L 100 100 L 0 100 Z"
figma-use path move <id> --dx 10 --dy -5
figma-use path scale <id> --factor 1.5
figma-use path scale <id> --factor 0.5 --origin-x 50 --origin-y 50
figma-use path flip <id> --axis x
figma-use path flip <id> --axis y
```

## Boolean Operations

```bash
figma-use boolean union "1:2 1:3"
figma-use boolean subtract "1:2 1:3"       # First minus rest
figma-use boolean intersect "1:2 1:3"
figma-use boolean exclude "1:2 1:3"
```

## Arrange

```bash
figma-use arrange                                       # All top-level nodes in grid
figma-use arrange "1:2 1:3 1:4"                         # Specific nodes
figma-use arrange --mode row --gap 60                   # Horizontal row
figma-use arrange --mode column --gap 80                # Vertical stack
figma-use arrange --mode grid --cols 3 --gap 40         # 3-column grid
figma-use arrange --mode squarify --gap 60              # Smart packing (d3 treemap)
figma-use arrange --mode binary --gap 60 --width 5000   # Balanced binary split
```

Modes: `grid` (default), `row`, `column`, `squarify`, `binary`.
`squarify` and `binary` use d3-hierarchy treemap for size-aware packing of mixed-dimension frames.

## Groups

```bash
figma-use group create "1:2 1:3 1:4"
figma-use group ungroup <group-id>
figma-use group flatten <id>               # Flatten to single vector
```

## Components

```bash
figma-use component add-prop <id> --name "Label" --type TEXT --default "Button"
figma-use component add-prop <id> --name "ShowIcon" --type BOOLEAN --default true
figma-use component add-prop <id> --name "Size" --type VARIANT
figma-use component edit-prop <id> --name "Label" --default "Click me"
figma-use component delete-prop <id> --name "Label"
```

## Analyze

Design analysis tools for discovery and audit.

```bash
# Clusters — find repeated patterns (potential components)
figma-use analyze clusters                 # Find all clusters
figma-use analyze clusters --limit 10      # Top 10 clusters
figma-use analyze clusters --min-count 5   # Require at least 5 instances
figma-use analyze clusters --min-size 50   # Skip nodes smaller than 50px

# Colors — palette usage
figma-use analyze colors                   # Colors by frequency
figma-use analyze colors --show-similar    # Find similar colors to merge
figma-use analyze colors --threshold 20    # Similarity threshold (0-50)

# Typography — font usage
figma-use analyze typography               # All font combinations
figma-use analyze typography --group-by size    # Group by font size
figma-use analyze typography --group-by family  # Group by font family
figma-use analyze typography --group-by weight  # Group by weight

# Spacing — gap and padding values
figma-use analyze spacing                  # All spacing values
figma-use analyze spacing --grid 8         # Warn if not divisible by 8px

# Snapshot — accessibility tree extraction
figma-use analyze snapshot                 # Snapshot current page
figma-use analyze snapshot --id <id>       # Snapshot specific node
figma-use analyze snapshot -i              # Interactive elements only
figma-use analyze snapshot --depth 6       # Limit tree depth
figma-use analyze snapshot --no-compact    # Show all wrapper nodes
```

All commands support `--json` for machine-readable output.

## Lint (Experimental)

```bash
figma-use lint                             # Lint current page with recommended preset
figma-use lint --page "Components"         # Lint specific page by name
figma-use lint --root <id>                 # Lint specific node
figma-use lint --preset strict             # Use strict preset
figma-use lint --preset accessibility      # A11y rules only
figma-use lint --preset design-system      # Maximum strictness
figma-use lint --rule color-contrast       # Run specific rule
figma-use lint --rule no-groups --rule no-hardcoded-colors  # Multiple rules
figma-use lint -v                          # Verbose with suggestions
figma-use lint --json                      # JSON output for CI
figma-use lint --list-rules                # Show all available rules
```

**Rules (17 total):**

| Category      | Rules                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------ |
| Design Tokens | `no-hardcoded-colors`, `consistent-spacing`, `consistent-radius`, `effect-style-required`  |
| Layout        | `prefer-auto-layout`, `pixel-perfect`                                                      |
| Typography    | `text-style-required`, `min-text-size`, `no-mixed-styles`                                  |
| Accessibility | `color-contrast`, `touch-target-size`                                                      |
| Structure     | `no-default-names`, `no-hidden-layers`, `no-deeply-nested`, `no-empty-frames`, `no-groups` |
| Components    | `no-detached-instances`                                                                    |

**Presets:** `recommended`, `strict`, `accessibility`, `design-system`

## Diff

```bash
figma-use diff create --from <id1> --to <id2>
figma-use diff create --from <id1> --to <id2> --output patch.diff
figma-use diff show <id> --fill "#FF0000" --opacity 0.5  # Show what would change
figma-use diff apply patch.diff
figma-use diff apply --stdin < patch.diff
figma-use diff apply patch.diff --dry-run
figma-use diff apply patch.diff --force    # Skip validation
figma-use diff visual --from <id1> --to <id2> --output diff.png
figma-use diff visual --from <id1> --to <id2> --threshold 0.05
```

## Import

```bash
figma-use import --svg '<svg>...</svg>'
figma-use import --svg "$(cat icon.svg)"
figma-use import --svg "$(cat icon.svg)" --x 100 --y 200
```

## Comments & Versions

```bash
figma-use comment list
figma-use comment add "Review this section"
figma-use comment add "Check alignment" --x 200 --y 100
figma-use comment add "Reply text" --reply <comment-id>
figma-use comment delete <id>
figma-use comment resolve <id>             # Mark comment as resolved
figma-use comment watch                    # Wait for new comment, exit when received
figma-use comment watch --timeout 60       # Timeout after 60 seconds
figma-use comment watch --json             # Output as JSON for automation
figma-use version list
```

## File & User Info

```bash
figma-use file info                        # File key and name
figma-use me                               # Current user info
figma-use get pages                        # All pages
figma-use get components                   # All components
figma-use get styles                       # All local styles
```

## Fonts

```bash
figma-use font list
figma-use font list --family "Inter"
figma-use font list --family "Roboto" --json
```

## Daemon

Keeps CDP connection warm for faster sequential commands (~25% speedup). Also required for pipe transport.

```bash
figma-use daemon start                     # Start daemon in background
figma-use daemon start --pipe              # Launch Figma with debug pipe (no patching needed)
figma-use daemon start --port 9333         # Daemon connects to a non-default CDP port
figma-use daemon start -f                  # Run in foreground
figma-use daemon stop                      # Stop daemon (kills Figma in pipe mode)
figma-use daemon status                    # Check daemon status
figma-use daemon restart                   # Restart daemon
figma-use daemon restart --pipe            # Restart with pipe transport
```

When daemon is running, all commands automatically use it. Falls back to direct CDP if daemon is unavailable.

If you started the daemon on a custom port, pass `--port <N>` to commands too (or set `FIGMA_PORT`). A mismatch is reported with a restart hint.

## System

```bash
figma-use status                           # Check connection
figma-use mcp serve                        # Start MCP server
figma-use mcp serve --port 8080            # Custom port
figma-use mcp                              # Show MCP config snippet
figma-use profile <command>                # Profile command via CDP
```

## Eval (Escape Hatch)

```bash
figma-use eval "return figma.currentPage.name"
figma-use eval "figma.currentPage.selection.map(n => n.name)"
figma-use eval "figma.createRectangle().resize(100, 100)"
```

## Render

```bash
figma-use render ./Component.figma.tsx
figma-use render ./Component.figma.tsx --props '{"title": "Hello"}'
echo '<Frame style={{w: 100, h: 100, bg: "#F00"}} />' | figma-use render --stdin
figma-use render --examples                # Show API reference
```

## Output Formats

All commands support `--json` for machine-readable output:

```bash
figma-use node get <id> --json
figma-use find --type FRAME --json
figma-use variable list --json
```

## Node ID Format

- Regular nodes: `session:local` (e.g., `1:23`, `45:678`)
- Elements inside instances: `I<instance-id>;<internal-id>` (e.g., `I1:23;4:56`)

Get IDs from `figma-use selection get` or `figma-use node tree`.

## Color Format

- Hex: `#RGB`, `#RRGGBB`, `#RRGGBBAA`
- Variable reference: `var:Variable/Name` or `$Variable/Name`
