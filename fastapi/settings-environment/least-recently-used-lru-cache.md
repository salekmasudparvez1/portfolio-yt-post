---
title: "Least Recently Used (LRU) Cache"
slug: "least-recently-used-lru-cache"
topic: "fastapi"
updated_at: "2026-12-31T16:30:14.454Z"
---
![image mybrs4po](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/image-mybrs4po.png)
Least Recently Used (LRU) is a cache eviction policy that keeps track of how recently data is used. When the cache has no space for new data, it removes the item that has not been accessed for the longest time and stores the new item instead.

- Frequently accessed data is given higher priority in the cache because it has a strong chance of being needed again soon.
- Data that stays unused for a long time is assigned lower priority and is removed first when the cache becomes full.

> [!Note]
> Example:  If a cache can store 3 pages and the access sequence is A -> B -> C -> A -> D, page B is evicted because it is the least recently used (LRU) item.


![ref:https://www.geeksforgeeks.org/system-design/lru-cache-implementation/](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/image-mybs0kga.png)

FastAPI uses an **LRU cache** to store the results of certain repeated operations, avoiding unnecessary recalculations.

For example, Python's `@lru_cache` decorator caches function results:

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def get_settings():
    return {"debug": True}
```

- `maxsize=128`: Stores up to 128 cached results.
- Repeated calls with the same arguments reuse cached results.
- When full, the least recently used entry is evicted.

**Why useful in FastAPI?**

- Reduces repeated computations.
- Improves response performance.
- Useful for environment settings and configuration loading.

**Important:** LRU cache is not an environment manager. It is a caching mechanism.
