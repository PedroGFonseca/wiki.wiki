## Relative imports from anywhere on the code base: 
```
module_path = '/my/absolute/path'  # must have an empty __init__.py file
if module_path not in sys.path:
    sys.path.append(module_path)
```

## Displaying full column width 
```
pd.set_option('max_colwidth', -1)
# ...
pd.reset_option('^display.', silent=True)
```
