# ChipDesignToolv2 — Device Visualizer

A markdown-driven die/package device visualizer. Define your device in a simple markdown template, and the tool renders an interactive visual with pin mapping.

## Features

- **Markdown input** — paste or edit a device definition in the left panel
- **Canvas visualizer** — renders die/package body with pins distributed on all four sides
- **Pin list** — right panel shows pin numbers, names, sides, and coordinates
- **Template generator** — auto-generates device markdown with counterclockwise pin distribution
- **Import / Save** — open `.md` files from disk or save your device definitions
- **Zoom & pan** — mouse wheel zooms at cursor position, double-click resets view
- **Die & Package modes** — supports both bare-die and hollow-frame package visuals

## Usage

1. Open `index.html` in any modern browser
2. Click **Generate Template** to create a new device, or paste markdown directly
3. Click **Load Device** to render
4. Click **Import Device** to open an existing `.md` file
5. Use **Save** to export the current definition

## Device Definition Format

```markdown
# Device Definition

## Device Info

- **Name**: `MyDevice`
- **Type**: `die`             <!-- die or package -->
- **Package Width**: `8.0`   <!-- mm, for package type -->
- **Package Height**: `8.0`

## Pads

| No. | Name | Side | X (mm) | Y (mm) |
|-----|------|------|--------|--------|
| 1   | PIN1 | Left | -2.500 | -1.575 |
```

- Pin numbering is counterclockwise, starting from the top of the left side
- Coordinates are relative to the geometric center `(0, 0)`
- If X/Y columns are omitted, positions are auto-calculated

## Files

| File | Description |
|------|-------------|
| `index.html` | Main application (single-page, no dependencies) |
| `template.md` | Markdown template reference |
| `DeviceLibrary/` | Example device definitions |
