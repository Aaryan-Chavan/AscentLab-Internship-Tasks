# IPL Data Chat — Ask Your Dataset Questions in Plain English

**Ascent Labs Data Science Internship — Bonus Task (Optional)**

For the optional bonus task, I built a **Chat With Your Data** assistant on top of the IPL dataset (`ipl_matches.csv`) from Task 1. Instead of writing manual pandas filters or SQL queries every time I want to check a cricket stat, I can just ask a question in plain English and get a real, data-backed answer.

To make it actually enjoyable to use inside Google Colab—rather than staring at a basic `input()` prompt—I also built a floating **React 19 chat popup** right inside the notebook output that talks directly to Python and DuckDB.

---

## The Dataset

* **File:** `ipl_matches.csv`
* **Size:** **1,243 matches** × **20 columns**
* **Coverage:** **19 IPL seasons** (**2008–2026**)
* **Loading:** Automatically pulls from the repository's GitHub Raw URL on a fresh Colab runtime (and caches locally for the session), so there is no need to manually re-upload the CSV every time Colab resets.

---

## How It Works Under the Hood

Feeding 1,243 rows directly into an LLM prompt wastes tokens and usually leads to counting mistakes. Instead, this project uses a **Text-to-SQL** pipeline:

1. **Dynamic Schema Profiling:** At startup, Python inspects `ipl_matches.csv` and extracts all 20 column names, data types, sample rows, and distinct values for key fields (`season`, `team1`, `team2`, `winner`, `result`, `stage`, `toss_decision`). This keeps the model from guessing team abbreviations or nonexistent columns.
2. **SQL Generation (Gemini API):** When you ask a question, the prompt (along with the last 3 turns of chat history for follow-ups) is sent to Gemini, which returns a single read-only DuckDB `SELECT` query—or flags the question as `UNANSWERABLE` if the data isn't in the CSV.
3. **Safe Execution + Auto-Repair:** A safety check blocks any write/DDL statements before DuckDB runs the query in memory. If DuckDB throws a syntax or type error, the error is sent back to Gemini once to automatically fix and re-run the query.
4. **Grounded Answer + Transparency:** The verified rows are passed back to Gemini to write a clean, plain-English answer. Both the static demo and the React popup let you expand the exact SQL query and result table to double-check the numbers.

---

## Verified Demo Results

Before launching the interactive React UI, the notebook runs 5 test prompts covering aggregations, win-rate math, multi-turn follow-up memory, and out-of-scope guardrails:

| \# | Question Asked | Verified Result from `ipl_matches.csv` |
| :--- | :--- | :--- |
| **1** | *Which team won the most matches in 2023?* | **Gujarat Titans** with **11** wins |
| **2** | *How often did teams winning the toss and choosing to field win the match?* | **446** wins out of **820** matches (**54.39%**) |
| **3** | *What was the highest first-innings score in the dataset?* | **287** runs |
| **4** | *Which venue was that match played at?* *(follow-up)* | **M Chinnaswamy Stadium, Bengaluru** |
| **5** | *Who took the most wickets in 2024?* *(guardrail test)* | **Guardrail triggered:** Flagged as out of scope since the CSV is match-level and does not track individual bowler wickets |

---

## Tech Stack & Practical Fixes

* **Data & Query Engine:** `pandas` + in-memory `duckdb`
* **LLM SDK:** `google-genai>=2.26.0`
* **Resilient Free-Tier Handling:** During testing, free-tier rate limits (`429`) and temporary demand spikes (`503`) caused default SDK calls to hang or fail. To fix this, I configured a **30-second timeout** with `HttpRetryOptions(attempts=1)` and added an automatic per-model fallback chain: `gemini-3.5-flash-lite` → `gemini-3.8-flash` → `gemini-4-hydrogen`
* **Interactive Frontend:** Embedded **React 19** floating chat window (loaded via `esm.sh` + `htm` with no build step) wired to Python through Google Colab's `output.register_callback` / `invokeFunction` bridge. Your `GEMINI_API_KEY` stays strictly in Python and is never exposed to browser JavaScript.

---

## How to Run the Notebook

1. Open the `.ipynb` file in **Google Colab**.
2. Click the **key icon (Secrets)** in the left sidebar, add a secret named `GEMINI_API_KEY` with your Google AI Studio key, and toggle **Notebook access** ON.
3. Run the cells top-to-bottom:
   * The dataset loads automatically from GitHub.
   * The static demo cell reproduces the 5 verified queries above.
   * The final cell opens the live **IPL Data Chat** React popup—pick a starter chip or type your own question, and click **Inspect SQL & Verified Data** on any reply to view the query and table.

---

## Limitations & Next Steps

* **Match-level scope:** Because `ipl_matches.csv` tracks match summaries rather than ball-by-ball deliveries, individual batting or bowling leaderboards are intentionally declined instead of hallucinated. Joining a deliveries table in DuckDB would unlock player-level stats.
* **Franchise rebrands:** Historical franchise name changes (like Delhi Daredevils / Delhi Capitals or Royal Challengers Bangalore / Royal Challengers Bengaluru) are currently handled through prompt rules; a dedicated mapping table would make cross-era queries even cleaner.