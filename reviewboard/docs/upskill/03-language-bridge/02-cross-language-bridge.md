# The Cross-Language Syntax Bridge (JS/TS ↔ Python)

This module acts as a dense, direct translation card for full-stack developers moving between TypeScript/Backbone on the client and Python/Django on the backend. Use this to quickly resolve syntax questions or map code concepts.

---

## 🗺️ The JS/TS ↔ Python Rosetta Table

| JavaScript / TypeScript | Python | Architectural Role in Review Board |
| :--- | :--- | :--- |
| `import { x } from './y';` | `from .y import x` | Package & Module Imports |
| `console.log(x);` | `import logging; logger.info(x)` | Operations Logging |
| `Promise.resolve(x)` | Synchronous (or `asyncio` Task) | Execution thread models |
| `const obj = { key: 'value' };` | `obj = {'key': 'value'}` | Dict / HashMap data storage |
| `arr.push(item);` | `arr.append(item)` | Appending items to arrays |
| `arr.map(x => x * 2);` | `[x * 2 for x in arr]` | Data collection transformations |
| `arr.filter(x => x.active);` | `[x for x in arr if x.active]` | Filtering collections |
| `interface User { id: number; }` | `class User(TypedDict): id: int` | Data contracts and typing profiles |
| `this` | `self` | Instance-scope class reference |
| `class Child extends Parent {}` | `class Child(Parent):` | Inheritance declarations |
| `undefined` / `null` | `None` | Null state value representation |
| `===` / `!==` | `==` / `!=` or `is` / `is not` | Value equality & Identity comparisons |

---

## 🔍 Concrete Syntax Comparison

### 1. Dictionary / Object Lookups
*   **JS/TS**:
    ```typescript
    const config = { host: 'localhost', port: 8080 };
    const host = config.host || 'default';
    const port = config['port'];
    ```
*   **Python**:
    ```python
    config = {'host': 'localhost', 'port': 8080}
    # Throws a KeyError if the key is missing!
    port = config['port']
    # Safely get with a default fallback value:
    host = config.get('host', 'default')
    ```

### 2. List Operations (Arrays vs Lists)
*   **JS/TS**:
    ```typescript
    const list = [1, 2, 3];
    list.push(4);
    const count = list.length;
    const item = list[0];
    ```
*   **Python**:
    ```python
    list = [1, 2, 3]
    list.append(4)
    # Use global built-in functions
    count = len(list) 
    item = list[0]
    ```

### 3. Class Definitions and Context
*   **JS/TS (TypeScript Class)**:
    ```typescript
    class BaseEditor {
        public isDirty: boolean;
        constructor() {
            this.isDirty = false;
        }
        public save() {
            this._runSave();
        }
    }
    ```
*   **Python (Django-compatible Model/Class)**:
    ```python
    class BaseEditor(object):
        # In Python, the constructor is __init__
        # "self" must be explicitly passed as the first parameter to every instance method
        def __init__(self):
            self.is_dirty = False

        def save(self):
            self._run_save()
    ```

### 4. String Operations & Interpolation
*   **JS/TS**:
    ```typescript
    const name = 'Author';
    const template = `Hello ${name}!`;
    const joined = ['a', 'b'].join(', ');
    ```
*   **Python**:
    ```python
    name = 'Author'
    # F-Strings: Prefixed with 'f', uses curly braces
    template = f'Hello {name}!' 
    # Notice the join direction: the separator acts as the caller!
    joined = ', '.join(['a', 'b'])
    ```
