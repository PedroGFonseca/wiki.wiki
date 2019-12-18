_Note: for jupyter stuff go to the [Jupyter section](https://github.com/PedroGFonseca/wiki/wiki/Jupyter)_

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