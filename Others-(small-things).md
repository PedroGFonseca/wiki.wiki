## Using hashlib 

```
import hashlib 
expected = '624b60c58c9d8bfb6ff1886c2fd605d2adeb6ea4da576068201b6c6958ce93f4'
assert hashlib.sha256(str(<some_number>).encode()).hexdigest() == expected 
```