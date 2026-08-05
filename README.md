# SAMARTH — Opinion Clustering Engine

A Streamlit app that takes a raw dump of tweets, groups them into semantic clusters, uses an LLM agent to build a three-level opinion taxonomy with per-tweet metrics, and then lets you ask questions about the resulting database in plain English.

The pipeline runs in three stages, mirroring the three tabs in the UI:

| Stage | Tab | What happens |
| --- | --- | --- |
| L1 — Ingestion | `DATA INGESTION` | Tweets are embedded, reduced with UMAP, and clustered with HDBSCAN |
| L2 — Enrichment | `NEURAL PROCESSING` | A Gemini agent labels each cluster with an L1/L2/L3 taxonomy and scores 10 metrics per tweet, writing to SQLite |
| L3 — Analytics | `COGNITIVE ANALYTICS` | A SQL agent answers natural-language questions and renders Plotly charts on request |

## How it works

**Clustering ([processor.py](processor.py))** — Text is cleaned (URLs and punctuation stripped), embedded with `all-MiniLM-L6-v2`, L2-normalized, projected to 5 dimensions with UMAP (cosine metric), and clustered with HDBSCAN (`min_cluster_size=3`, EOM selection). A second 2-D UMAP projection is computed purely for the scatter plot. Points HDBSCAN can't assign get label `-1` and are shown as noise.

**Taxonomy agent ([data_generator.py](data_generator.py))** — For each cluster, up to 10 tweets are sent to `gemini-2.5-flash` along with the taxonomy already in the database, so the model reuses existing L1/L2 categories instead of inventing near-duplicates. Output is constrained by a Pydantic schema (`EnrichedTweet`) covering the hierarchy plus ten metrics: sentiment, polarity, subjectivity, sarcasm probability, political leaning, emotion, virality score, call-to-action flag, fact-vs-opinion, and urgency.

**Storage ([db.py](db.py))** — A SQLite star schema in `twitter_analytics.db`: `dim_taxonomy` holds the unique `(l1_macro, l2_meso, l3_micro)` hierarchy, `fact_tweets` holds the text, the ten metrics, the HDBSCAN cluster id, and a foreign key to the taxonomy row. Taxonomy inserts use `INSERT OR IGNORE` against a uniqueness constraint, so repeated runs deduplicate themselves.

**Analytics agent ([analytics_agent.py](analytics_agent.py))** — A LangChain tool-calling agent gets the live schema in its system prompt and an `execute_sql` tool. When a chart is requested it emits a JSON block describing the SQL, chart type, and axes, which the app parses and hands to Plotly.

## Setup

```bash
pip install -r requirements.txt
```

Then run:

```bash
streamlit run app.py
```

Paste a Google API key into the sidebar — it's required for stages L2 and L3. Stage L1 (clustering) runs entirely locally and needs no key. The first run downloads the sentence-transformer model, so expect a delay.

## Input format

Upload a JSON file that is either a list of tweet objects, or an object whose first key maps to that list. Each object needs at least a `text` field; extra fields are carried through. `temp_upload.json` in this repo is a 500-tweet sample under an `"india"` key:

```json
{
  "india": [
    {
      "text": "This win is dedicated to the armed forces of India ...",
      "likes": "228",
      "retweets": "52",
      "analytics": "539"
    }
  ]
}
```

## Usage

1. **Ingest** — upload your JSON and hit *Initiate HDBSCAN Protocol*. You get the UMAP manifold plot plus counts for tweets, clusters, and noise points.
2. **Enrich** — hit *Engage Taxonomy Agent*. It walks the clusters one at a time (noise is skipped), showing a progress bar, and appends to the database.
3. **Query** — ask things like *"Show distribution of emotions in political tweets"* or *"Which L2 topics have the highest average virality?"*. Ask for a chart explicitly and you'll get one.

## Files

| File | Purpose |
| --- | --- |
| [app.py](app.py) | Streamlit UI, three-tab flow, chat history, chart rendering |
| [processor.py](processor.py) | Loading, cleaning, embeddings, UMAP, HDBSCAN |
| [data_generator.py](data_generator.py) | Taxonomy agent and the Pydantic output schema |
| [db.py](db.py) | SQLite star schema and insert/query helpers |
| [analytics_agent.py](analytics_agent.py) | Natural-language-to-SQL agent |
| [requirements.txt](requirements.txt) | Dependencies |
| `temp_upload.json` | Sample dataset (500 tweets) |

## Notes and limitations

- The database file `twitter_analytics.db` is created on first run in the working directory and persists between sessions. Delete it to start fresh.
- Enrichment caps each cluster at 10 tweets to keep demo runs fast; raise the `.head(10)` in [app.py](app.py) to process more.
- Tweets are matched to agent output by list index, which assumes the model preserves input order.
- The API key is entered in the sidebar and set as an environment variable for the process — it is not written to disk.
