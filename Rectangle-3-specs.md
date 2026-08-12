## Figma Component: Rectangle 3

### Figma URL
[\[Paste Figma frame URL here\]](https://www.figma.com/design/WGc5ThxRbh2RwjFVsVa3oe/Portfolio_Content-Marketing?node-id=0-1&p=f&t=1FoTXHds8kgXTeO1-0)

### Implementation Instructions
1. Use get_screenshot on the Figma URL above and **save it to `.figma/rectangle_3.png`** (relative to working directory). Reference this local file whenever you need to check the design — do not call get_screenshot again.
2. Read the anatomy tree below to understand the component structure.
3. Read the YAML specs — it has every layer, color, font, spacing, and token value you need.
4. Check the project's working directory or `package.json` for the icon library in use (e.g. Phosphor, Lucide, Heroicons). Use matching icons from that library based on the `instance_of` names in the anatomy (e.g. `instance_of: ForkKnife` → use ForkKnife from the detected library).
5. Check the project's `package.json` to detect the framework in use, then build the component accordingly.
6. Build the component exactly as specified. Match the structure, styles (fills, strokes, fonts), and layout (direction, gap, padding).
7. Use resolved_tokens to map token names to actual values (e.g. hex colors, font names).
8. Keep it minimal — only implement what the specs describe, nothing more.
9. **Visual QA** — render your component at 841×15499px (1x scale, no device emulation). Take a screenshot and compare with `.figma/rectangle_3.png`. Verify:
   - Layout structure matches (correct direction, nesting, alignment)
   - Spacing is correct (gap, padding values from specs)
   - Colors match fills/strokes in the spec (within #±02 per channel)
   - Font sizes, weights, and families match
   - Border radius values match
   - Text content is complete (no unintended truncation)
   Fix any differences and re-compare until all checks pass.

### Component Anatomy
```
- Rectangle 3 (RECTANGLE)
```

### Specs Data (YAML)
```yaml
schema: specs-plugin.agent_pack.v14.yaml.compact
generated_at: "2026-06-29T16:15:58.129Z"
selection:
  node_id: "64:8792"
  name: Rectangle 3
  type: RECTANGLE
defaults_omitted:
  justify: flex-start
  align: flex-start
  direction: row
summary:
  anatomy_nodes_total: 1
  property_groups_total: 0
  property_variants_total: 0
  variable_refs_total: 0
  instance_templates: 0
  deduplicated_instances: 0
  chunks_total: 1
  runtime_budget:
    max_anatomy_elements: 4000
    max_anatomy_records: 4000
    max_property_records: 200
    max_layout_specs: 120
    max_variant_options: 8
    max_anatomy_variants: 20
    max_canvas_text_chunks: 3
  truncated:
    anatomy: false
    anatomy_included: 1
    anatomy_dropped: 0
    properties: false
    properties_included: 0
    properties_dropped: 0
mcp_playbook:
  tools:
    [get_metadata, get_design_context, get_screenshot, get_variable_defs]
  parse_root: chunks
  preferred_keys:
    [node_id, kind, items]
chunks:
  - chunk_id: anatomy_1
    kind: anatomy
    item_count: 1
    items:
      - node_id: "64:8792"
        name: Rectangle 3
        type: RECTANGLE
        w: 841
        h: 15499
        fill: "#FFFFFF"
```

<!-- chars: 2999 | ~tokens: 775 -->