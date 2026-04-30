---
aliases: 23af16ef-55b7-414d-afd5-47a508e778ad
modified: 2026-02-17 11:14:27
---
#### command line
```bash
rm -rf /path/to/yourproject/flask_session/*
```
#### flask caching library is another option
```python
from flask_caching import Cache
cache = Cache(app)

# To clear all cache

cache.clear()
```
