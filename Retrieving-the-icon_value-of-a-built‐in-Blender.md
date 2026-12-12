To get the integer `icon_value` of a built-in Blender icon from its string name:

```python
def get_icon_value(str):
    icon_items = bpy.types.UILayout.bl_rna.functions["prop"].parameters["icon"].enum_items
    if icon_name in icon_items:
        return icon_items[icon_name].value
    return 0  # Returns 'NONE' (0) if not found
```

* [python - Is there a way to get icon_value for the UIList using icon name from enum? - Blender Stack Exchange](https://blender.stackexchange.com/questions/224015/is-there-a-way-to-get-icon-value-for-the-uilist-using-icon-name-from-enum)