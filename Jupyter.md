## Relative imports from anywhere on the code base: 
```
module_path = '/my/absolute/path'  # must have an empty __init__.py file
if module_path not in sys.path:
    sys.path.append(module_path)
```

