---
title: "Getting Started with FastAPI: A Beginner-Friendly Guide with Code Examples"
slug: "getting-started-with-fastapi-guide"
topic: "fastapi"
updated_at: "2026-12-24T12:55:03.618Z"
---
![Getting Started with FastAPI](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/389289ec-c483-41e1-82de-d33307c044bc-my1kc1q3.webp)
### 1. Install FastAPI

The official FastAPI documentation now recommends using **`uv`** (a fast Python package manager) with the `[standard]` extra so you get the CLI, Uvicorn server, and helpful defaults automatically.

**Option A: Using `uv` (Recommended)**

```bash
uv init awesome-project --bare
cd awesome-project
uv add "fastapi[standard]"

```

**Option B: Using `pip`**

```bash
pip install "fastapi[standard]"

```

*(Always keep `"fastapi[standard]"` in quotes so it works across all terminals.)*

---

### 2. Create Your First API (`main.py`)

Create a file named `main.py` and add this code. It covers a basic GET route, path parameters, query parameters, and a POST/PUT request body with automatic validation using **Pydantic**.

```python
from fastapi import FastAPI
from pydantic import BaseModel

# 1. Create the FastAPI instance
app = FastAPI()

# 2. Define a data model for request bodies
class Item(BaseModel):
    name: str
    price: float
    is_offer: bool | None = None

# 3. Root endpoint (GET)
@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}

# 4. Path & query parameters (GET)
# Example URL: /items/5?q=somequery
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}

# 5. Request body with automatic validation (PUT)
@app.put("/items/{item_id}")
def update_item(item_id: int, item: Item):
    return {"item_id": item_id, "item_name": item.name, "price": item.price}

```

*(Tip: If your code uses `await` for databases or external APIs, change `def` to `async def`.)*

---

### 3. Run the Development Server

Start your server with auto-reload enabled:

* **With `uv`:**
```bash
uv run fastapi dev

```


* **With `pip`:**
```bash
fastapi dev main.py

```



Your API will start running at **`[http://127.0.0.1:8000](http://127.0.0.1:8000)`**.

---

### 4. Test With Built-In Interactive Docs

FastAPI automatically generates two user-friendly documentation pages directly from your code:

* **Swagger UI (Interactive testing):** Open **`[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)`**. Click any endpoint, select **"Try it out"**, fill in sample values, and hit **"Execute"** to test requests live.
* **ReDoc (Clean reference view):** Open **`[http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)`** for an alternative, readable API reference.

When you're ready to deploy for production, swap `dev` for `run`:

```bash
fastapi run main.py

```

Would you like an example of connecting this to a database (like SQLite) or setting up CORS so a frontend app can talk to it?
![389289ec c483 41e1 82de d33307c044bc my1kc1q3](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/389289ec-c483-41e1-82de-d33307c044bc-my1kc1q3.webp)

![389289ec c483 41e1 82de d33307c044bc my1kc1q3](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/389289ec-c483-41e1-82de-d33307c044bc-my1kc1q3.webp)

![389289ec c483 41e1 82de d33307c044bc my1kc1q3](https://raw.githubusercontent.com/salekmasudparvez1/portfolio-yt-post/main/fastapi/assets/389289ec-c483-41e1-82de-d33307c044bc-my1kc1q3.webp)
