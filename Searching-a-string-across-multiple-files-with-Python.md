```python
# Source - https://stackoverflow.com/a/60307954
# Posted by accdias
# Retrieved 2026-11-24, License - CC BY-SA 4.0

from pathlib import Path

#path = Path("C:/Program Files/Blender Foundation/Blender 5.3/5.3/scripts/startup/bl_ui")
path = Path("C:/Program Files/Blender Foundation/Blender 5.3/5.3/scripts/startup/bl_operators")

search_string = 'status_text_set'
print("=== Searching ===")

for o in path.rglob('*.py'):
    if o.is_file():
        text = o.read_text()
        if search_string in text:
            print(o)
            #print(text)
```