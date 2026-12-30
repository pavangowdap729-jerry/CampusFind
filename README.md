# CampusFind — DSA-Based Campus Lost & Found Management System

> **Chanakya University, Bangalore · School of Engineering · V Semester, B.Tech., 2026-27**  
> Summative Assessment: Mini-Project | Data Structures and Algorithms  
> **Live URL:** _Add your Render URL here after deploying (e.g., `https://campusfind-dsa.onrender.com`)_

CampusFind brings scattered lost-and-found reports into one web application powered by **custom, from-scratch data structures and algorithms** (no library shortcuts replace the assessed DSA logic) paired with SQLite persistence.

## Features & Functional Requirements (F1–F7)

| Module | Requirement | Implementation |
| --- | --- | --- |
| **F1** | Report lost & found items (add, view, edit, delete) | Custom singly `ItemLinkedList` (`dsa/linked_list.py`) synced with SQLite |
| **F2** | Search items by name, category, ID, or normalized name | `linear_search_items` (`dsa/search_sort.py`) + custom chaining `HashTable` (`dsa/hash_table.py`) |
| **F3** | Sort items by name or date & compare algorithms | `bubble_sort_items` (with early exit) & `insertion_sort_items` (`dsa/search_sort.py`) |
| **F4** | Identify potential matches with reasons | `ItemMatcher` (`dsa/matcher.py`) indexes found items by category in a `HashTable`, then scores name, location, and date rules |
| **F5** | Manage item claims in FIFO order (private reviewer mode) | Custom linked-node `ClaimQueue` (`dsa/queue_ds.py`) gated by `REVIEWER_PASSWORD` |
| **F6** | Undo recently deleted records in LIFO order | Custom linked-node `UndoStack` (`dsa/stack_ds.py`) restoring SQLite, Linked List, and Hash Tables |
| **F7** | Performance comparison vs theoretical complexity | Live benchmarks on `n = 50, 100, 500` records (`benchmarks.py`, `/performance` route) |

## Time & Space Complexity

| Data Structure / Algorithm | Best | Average | Worst | Space |
| --- | --- | --- | --- | --- |
| Linked List (tail insert / delete) | O(1) / O(1) | O(1) / O(n) | O(1) / O(n) | O(n) |
| Hash Table (chaining insert / lookup) | O(1) | O(1) | O(n) | O(n + m) |
| Linear Search | O(1) | O(n) | O(n) | O(1) |
| Bubble Sort (early exit) | O(n) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Claim Queue (FIFO enqueue / dequeue) | O(1) | O(1) | O(1) | O(n) |
| Undo Stack (LIFO push / pop) | O(1) | O(1) | O(1) | O(n) |

## Project Structure

```text
CampusFind/
├── app.py                  # Flask routes & synchronized DSA engine
├── db.py                   # SQLite persistence layer
├── seed_data.py            # 60 synthetic records + 3 sample pending claims
├── benchmarks.py           # F7 benchmarks for n = 50, 100, 500
├── dsa/
│   ├── linked_list.py      # F1: Singly Linked List
│   ├── hash_table.py       # F2 & F4: Hash Table with separate chaining
│   ├── search_sort.py      # F2 & F3: Linear Search, Bubble Sort, Insertion Sort
│   ├── queue_ds.py         # F5: FIFO Claim Queue
│   ├── stack_ds.py         # F6: LIFO Undo Stack
│   └── matcher.py          # F4: Category hash-indexed rule-based matcher
├── templates/              # Jinja2 HTML views
├── static/style.css        # Responsive UI styling
├── tests/test_campusfind.py# Unit & edge-case tests
├── requirements.txt
├── Procfile
├── render.yaml
└── .env.example
```

## Local Setup

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. (Optional) Configure environment variables
cp .env.example .env

# 4. Run tests & benchmarks
python3 -m unittest discover -s tests -v
python3 benchmarks.py

# 5. Start the web app (automatically seeds 60 synthetic records on first run)
python3 app.py
```

Open `http://127.0.0.1:5000` in your browser.

- **Reviewer Claim Queue (`/claims`)**: Protected by `REVIEWER_PASSWORD` (default for local demos: `reviewer-demo-2026`). Always override `SECRET_KEY` and `REVIEWER_PASSWORD` in production.

## Deploying to Render

1. Push this repository to GitHub (ensure `.env` and `*.db` remain gitignored).
2. In [Render](https://render.com), choose **New → Blueprint** and select your GitHub repository (Render reads `render.yaml` automatically).
3. Set a strong `REVIEWER_PASSWORD` when prompted.
4. Once live, copy the public URL back into the top of this README.

## Privacy & Security

- All seeded records and sample claims are strictly **synthetic** — do not upload real personal information to a public demo.
- Never commit `.env` files, passwords, or API keys to GitHub.
