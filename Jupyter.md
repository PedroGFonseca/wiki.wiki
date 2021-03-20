## Relative imports from anywhere on the code base:

Note: 
- The path is as appears if you pwd
- If using pycharm it's probably something like `/Users/<username>/PycharmProjects/<project name>`
 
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
