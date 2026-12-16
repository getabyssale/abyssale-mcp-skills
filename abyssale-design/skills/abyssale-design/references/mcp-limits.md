# Not available through the MCP

These settings exist in Abyssale designs but can't be set through `import_design_from_json`, and the export (`get_design_as_import`) doesn't carry them. Don't invent a property for them: tell the user plainly that the setting isn't available through the MCP.

| Setting | Notes |
|---|---|
| Text: Max lines, Balance text visually, Truncate text | No import property (`max_lines` and `text_harmony` are rejected). Use `min_font_size` and a realistic box to control fitting |
| Custom HTML code layer (animated designs) | Not an import type; `get_design` may list it as `code`, with no overridable attributes |
| Video: fitting, alignment, masks | Not import properties for video layers |

A static design can be changed in place with `edit_design`, which keeps every setting it doesn't touch ([editing](import-and-mcp.md#edit-a-saved-design)). Before re-importing a corrected copy of an existing design, read every export warning (`property_not_representable`): the listed settings are lost in the new version. Tell the user which ones, before they approve the new version.
