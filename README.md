# AI-CiteBot

**AI-CiteBot** is a Streamlit web app that automates academic research discovery. Give it a topic, and it searches scholarly sources across the web, scrapes and filters the results for relevance, uses Google's Gemini models to pick the single best paper, summarizes it, suggests related topics to explore next, and lets you ask follow-up questions about what it found — all wrapped in a retro-futuristic, cyberpunk-themed UI.

---

## Features

- **Scoped academic search** — queries Google restricted to trusted scholarly domains (arXiv, Nature, PubMed/NCBI, Science.org, IEEE Xplore, ACM Digital Library, JAMA Network, The Lancet, Cell, ResearchGate, ScienceDaily, The Conversation).
- **Automated scraping & filtering** — pulls page content with BeautifulSoup and discards anything that isn't actually relevant to your topic using fuzzy text matching.
- **AI-powered ranking** — Gemini reviews the shortlisted candidates and selects the single most relevant, informative source, with a stated reason for its choice.
- **AI summarization** — generates a concise, detailed paragraph summary of the selected paper.
- **Follow-up Q&A ("Ask Maira")** — ask additional questions about the selected paper and get contextual answers grounded in its summary.
- **Related topic suggestions** — surfaces three related research topics/keywords to guide further exploration.
- **Local caching** — previously analyzed topics are saved to `memory.json`, so repeat queries return instantly without re-running the full pipeline.
- **Themed UI** — a custom dark, neon-grid "techno-futuristic" interface defined in `style.css`.

## Tech Stack

| Component         | Technology |
|-------------------|------------|
| UI / App Framework| [Streamlit](https://streamlit.io/) |
| Web Search        | [googlesearch-python](https://pypi.org/project/googlesearch-python/) |
| Scraping          | [Requests](https://pypi.org/project/requests/) + [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) |
| Relevance Filter   | [FuzzyWuzzy](https://pypi.org/project/fuzzywuzzy/) (+ `python-Levenshtein` for speed) |
| AI / LLM           | [Google Gemini API](https://ai.google.dev/) via `google-generativeai` |
| Config             | [python-dotenv](https://pypi.org/project/python-dotenv/) |
| Styling            | Custom CSS (Orbitron / Roboto Mono fonts) |

## How It Works

The pipeline in `main.py` is organized as a small chain of single-purpose "agents" coordinated by a `supervisor()` function:

1. **Cache check** — if the topic has already been analyzed, the cached result is returned immediately from `memory.json`.
2. **Generation agent** — builds a Google search query scoped to a list of trusted academic/scientific domains and retrieves candidate URLs.
3. **Scraping** — each candidate page is fetched and its main textual content extracted (PDFs, search/Scholar pages, and non-HTML responses are skipped).
4. **Reflection agent** — uses fuzzy string matching (`fuzzywuzzy`) to discard scraped pages that aren't actually relevant to the topic.
5. **Ranking agent** — sends the shortlisted candidates' titles/snippets to Gemini and asks it to pick the single best option, returning both the chosen paper and a human-readable justification.
6. **Summarization agent** — asks Gemini to generate a ~150–200 word summary of the selected paper's content.
7. **Related topics agent** — asks Gemini for three related topics/keywords based on the original query and the summary.
8. **Result caching** — the final result (title, link, summary, ranking reason, related topics, considered links) is written to `memory.json` for instant future lookups.

The Streamlit front-end (`app.py`) renders the topic input form, the selected paper and its summary, the list of all links considered during ranking, the suggested related topics, and a follow-up question box ("Ask Maira") that queries Gemini again using the summary as context.

## Prerequisites

- Python 3.9+
- An API key for Gemini

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/AI-CiteBot.git
   cd AI-CiteBot
   ```

2. **Create and activate a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate      # macOS/Linux
   venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your Gemini API key**

   Create a `.env` file in the project root:
   ```env
   GOOGLE_API_KEY=your_google_ai_api_key_here
   ```
   Alternatively, export it as a system environment variable.

## Usage

Run the Streamlit app:

```bash
streamlit run app.py
```

This opens the app in your browser (default `http://localhost:8501`). Enter a research topic (e.g. *"quantum entanglement applications"*) and click **Analyze Topic**. Once results appear, you can ask a follow-up question about the selected paper in the **Ask Maira** box.

You can also run the core pipeline directly from the command line for testing, without the UI:

```bash
python main.py
```

## Configuration

Key tunables live at the top of `main.py`:

| Constant | Default | Purpose |
|---|---|---|
| `GEMINI_FLASH_MODEL` | `gemini-3.5-flash` | Fast model used for ranking, follow-up Q&A, and related topics |
| `GEMINI_PRO_MODEL` | `gemini-3.1-pro` | Higher-quality model used for summarization |
| `NUM_GOOGLE_RESULTS` | `10` | Number of search results requested per query |
| `NUM_PAPERS_TO_RANK` | `7` | Max number of relevant papers sent to the LLM for ranking |
| `CONTENT_SCRAPE_LIMIT` | `3500` | Max characters kept from each scraped page |
| `RANKING_SNIPPET_LENGTH` | `1500` | Max characters of each paper shown to the LLM during ranking |
| `SUMMARY_CONTEXT_LIMIT` | `3500` | Max characters of content sent to the LLM for summarization |
| `MEMORY_FILE` | `memory.json` | Path to the local cache file |
