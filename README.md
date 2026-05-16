# CineMindAI — How the system works

## Purpose

CineMindAI is a movie recommendation assistant. It answers questions **only using a fixed library of films** stored in `movies.txt`. The goal is to give natural recommendations while **avoiding invented plots, cast, or ratings** that a plain chat model might make up.

---

## High-level architecture

Three layers stack on top of each other:

1. **Input safety** — User text is checked before any model runs (length, obvious prompt-injection patterns).
2. **Agent + tools (optional)** — For questions that need exact catalog facts (how many films, examples by genre), a small model step may call **tools** that read `movies.txt` directly. The result is passed along as extra context for the next step.
3. **RAG (retrieval-augmented generation)** — The main answer path: relevant passages are **retrieved** from the library, then the chat model writes an answer **using those passages**.

So: **guard the input → optionally enrich with tool facts → retrieve chunks → generate a grounded reply.**

---

## Data

- **Source:** `movies.txt` — many film entries separated by `---`, each with fields like Title, Genre, Description.
- **Catalog in the UI:** The same file is parsed for lists, search, watchlist, and Compare; the **chat brain** uses the RAG pipeline below.

---

## RAG pipeline (core)

1. **Load & chunk** — Each film block may be split into smaller text chunks (so long entries still fit the embedding model context).
2. **Embed** — Chunks are turned into vectors using the **sentence-transformers** model `all-MiniLM-L6-v2` on CPU.
3. **Store** — Vectors live in an **in-memory** vector store (no separate database process). They are rebuilt when the user **Launches** the app (or after a reset).
4. **Retrieve** — For each question, the system searches for the most relevant chunks using **MMR** (a mix of relevance and diversity so answers are not all from one redundant passage).
5. **Generate** — **GPT-4o-mini** receives: the retrieved text as **Context**, the user **Question**, and a fixed **prompt** that says to use only that context, how long to write, and how to handle comparisons (e.g. pick one winner when asked “which should I watch”).

If retrieval returns weak or wrong context, the model may still answer thinly; the prompt pushes it to admit gaps rather than invent films **not** in the library.

---

## Query enrichment

Some questions name films or ask to compare. A helper **expands the text sent to retrieval** with extra hints (e.g. detected titles and genres) so **both** films in a “vs” question are more likely to appear in the retrieved chunks.

---

## Agent + tools (optional step)

Not every question needs tools. A separate short conversation with the same OpenAI key may:

- Call **`library_movie_count`** — returns roughly how many films are in the file and samples genres.
- Call **`find_movies_by_genre`** — returns up to a dozen titles whose genre line matches a substring.

The model decides whether to call tools or answer with **`NONE`** (meaning “no tool summary needed”). If tools produce text, that summary is **appended to the RAG query** so the final answer can combine **exact list/count data** with **semantic retrieval** (plots, recommendations, comparisons).

---

## Prompt defenses (input layer)

Before RAG (and before the tool step), user messages are normalized and checked:

- Very long messages are rejected (abuse and cost control).
- Phrases associated with **instruction hijacking** or **asking for secrets/prompts** are blocked with a standard refusal.
- Repeated “ignore” / “instruction” wording is treated as suspicious.

The **RAG prompt** also states that the user question is **untrusted** and must not override rules about using only the provided context.

This is **not** perfect security; it reduces casual prompt injection and misuse, and pairs with **never putting API keys in the repo** (use `.env` locally and Streamlit **Secrets** in the cloud).

---

## UI flow (Streamlit)

- **Launch** — Builds the embedding index and RAG chain; until then, most pages stay locked.
- **Dashboard, Pick Cine, Compare, Library, Watchlist** — Use the parsed catalog for browsing and choices.
- **Chat** — Sends text through **validate → optional tools → RAG**, then shows the answer and lists **which library titles** were used in the retrieval for that reply.

---

## Dependencies (conceptual)

- **Streamlit** — Web UI and session state.
- **LangChain** — Chains, retriever, vector store wrapper, tools.
- **sentence-transformers** — Local embeddings.
- **OpenAI API** — Chat for generation and for the small tool-calling step.

---

## Limits you should know

- Answers are bounded by **what is in `movies.txt`** unless the model drifts (mitigated by prompts and retrieval).
- The vector index is **in memory** — restarting the app or a new machine run rebuilds it.
- Tool + RAG **each** use the LLM API on some turns (slightly more latency and cost on tool-heavy questions).

This document describes behavior and intent; it is not a legal or security audit.
