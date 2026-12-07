A general purpose, interpreted, dynamically-typed language

- **Interpreted** - no seperate compile step producing a binary (like C or Go). - You run the `.py` file directly and the Python interpreter executes it line by line (technically it compiles to bytecode first, but you never see that). This makes it fast to iterate but slower to execute than compiled languages.
- **Dynamically-typed** — you don't declare variable types (`x = 5` works, no `int x = 5` needed). The type is checked at runtime, not compile time. Great for speed of writing, but means type errors surface later (when the code runs) rather than earlier (when you build it).
- **General-purpose** — unlike, say, SQL (built only for querying databases) or CSS (built only for styling), Python isn't tied to one job. That's exactly why it's everywhere.

### Where it sits in a stack

Python is almost always a **backend/server-side or tooling language** — not something that runs in a browser like JavaScript does. Rough map:

| Layer                | Python's role                                                                |
| -------------------- | ---------------------------------------------------------------------------- |
| Frontend (browser)   | Not used — this is JS/HTML/CSS territory                                     |
| Backend/API          | Very common — frameworks like **Django**, Flask, FastAPI                     |
| Automation/scripting | Extremely common — this is probably 80% of what you'll use it for day-to-day |
| Data/ML/AI           | Dominant — pandas, NumPy, PyTorch, TensorFlow                                |
| DevOps/infra tooling | Common — **Ansible** is Python-based, lots of CLI tools                      |
| Systems/embedded     | Rare — too slow/heavy, that's C/C++/Rust territory                           |
