# llm-saas-reference

Sanitized reference architecture for an AI-powered coaching platform, extracted from a production SaaS app I built and operate. This repo shows the RAG pipeline, LLM integration patterns, and backend structure — client data, business branding, and credentials have been stripped or replaced with placeholders.

## What this is

A full-stack coaching platform where clients get AI-assisted program guidance grounded in a curated knowledge base rather than raw LLM output. The core problem: generic LLM responses aren't trustworthy for domain-specific coaching content, so retrieval needs to ground every answer in vetted source material.

## Architecture

```
Obsidian vault (source of truth)
        │  markdown notes, structured by domain
        ▼
Ingestion script (chunk + embed)
        │
        ▼
Supabase Postgres + pgvector
        │  semantic similarity search
        ▼
Next.js 15 API routes
        │  retrieval → prompt assembly → Claude API call
        ▼
Anthropic Claude API
        │
        ▼
Client-facing chat / content generation UI
```

## Key components

**Retrieval (RAG)**
- Source content authored and maintained in Obsidian, exported and chunked on a schedule
- Embeddings stored in Supabase using the `pgvector` extension
- Similarity search (cosine distance) retrieves top-k relevant chunks before every LLM call
- Retrieved context is injected into the prompt so responses stay grounded in the actual knowledge base instead of the model's general training data

**Generation**
- Anthropic Claude API for both structured content generation (program builders, check-in summaries) and conversational client chat
- Prompts are versioned and kept separate from application code so they can be iterated without a redeploy

**Backend**
- Next.js 15 API routes handle the retrieval → prompt assembly → generation → response pipeline
- PostgreSQL (via Supabase) for both relational client data and vector storage in the same database, avoiding a separate vector DB dependency

## Why this approach

Running the vector store inside Postgres (pgvector) instead of a standalone vector database kept the stack simpler for a small production app — one database to manage, one connection pool, transactional consistency between client records and embeddings.

Using Obsidian as the authoring layer meant subject-matter content could be written and organized like notes, then piped into the retrieval system programmatically, rather than maintaining a separate CMS.

## Status

Live in production, actively used by paying clients. This repo is a sanitized extract for portfolio purposes — see code comments for what's been redacted/replaced with placeholders (`{{CLIENT_ID}}`, `{{API_KEY}}`, etc.).

## Stack

Next.js 15 · Supabase (Postgres + pgvector) · Anthropic Claude API · TypeScript · Vercel
