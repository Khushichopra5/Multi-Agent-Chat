# Multi-Agent Chat

Backend-focused multi-agent chat system built around retrieval-augmented generation, agent routing, and persistent conversation state.

## Overview

This project explores how to build a production-oriented chat backend that can route requests across multiple specialized agents instead of relying on a single LLM flow. The system is designed to support:

- conversational assistance
- retrieval-augmented question answering
- analytics-oriented agent responses
- persistent short-term and long-term conversation memory

## Core Ideas

- Master-agent orchestration for dynamic request routing
- RAG pipelines for knowledge-grounded responses
- Redis-backed short-term memory
- PostgreSQL-backed persistent conversational state
- Selective retrieval to avoid unnecessary vector lookups

## Tech Stack

- Python
- Django
- LangChain
- Redis
- PostgreSQL

## Planned Capabilities

- Multi-agent router for intent-based dispatch
- Chat history and memory management
- Retrieval layer for external knowledge grounding
- Conversation session persistence
- Backend APIs for chat interactions

## Status

Repository scaffold and documentation initialized. Implementation will focus on backend orchestration, memory management, and retrieval workflows.
