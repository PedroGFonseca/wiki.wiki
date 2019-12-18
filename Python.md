## Paths in jupyter (for importing) 
```
module_path = '/Users/pedrofonseca/PycharmProjects/rawsauce/rawsauce/'
if module_path not in sys.path:
    sys.path.append(module_path)
```

## Json

### Dumping into json file 
```
import json
with open(path, 'w') as fp:
    json.dump(data, fp)
```

### Loading from json file
```
with open(path) as f:
    d = json.load(f)
```