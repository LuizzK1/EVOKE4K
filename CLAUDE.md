# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**EVOKE4K** is a high-performance 4K streaming platform focused on content distribution, scalability, and modern media technologies.

> This repository is in its initial stage. The codebase has not yet been scaffolded. As the project evolves, update this file with build commands, architecture decisions, and conventions.

## Current State

Only a `README.md` exists. When the stack is chosen and scaffolded, add the following sections here:

- **Build & dev commands** — how to install dependencies, start the dev server, build for production, run linters, and run the test suite (including how to run a single test file).
- **Architecture overview** — key layers (ingest, transcoding, CDN distribution, playback client), how services communicate, and where the critical path for a 4K stream lives.
- **Environment setup** — required env vars, external service dependencies (CDN providers, DRM, storage), and any local mocking strategies.
- **Conventions** — branching strategy, commit message format, and any domain-specific patterns (e.g., codec handling, adaptive bitrate logic).
