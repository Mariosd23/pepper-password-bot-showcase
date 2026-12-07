# Pepper Password Bot — Public Case Study

**Focus:** Offline speech AI, audio ingestion and extraction guardrails  
**Source code:** Private  
**Status:** Local prototype, currently disabled pending runtime revalidation

## Overview

A local automation that records scheduled Greek radio announcements, transcribes them with faster-whisper, extracts competition passwords, submits entries to a Google Form and presents results on a local dashboard.

## My work

- Built resilient FFmpeg audio capture, overlapping transcription windows and Greek/English extraction rules.
- Added larger-model verification for missing or conflicting reads, ambiguity flags and daily submission deduplication.
- Implemented delivery-confirmation checks, JSONL/Markdown audit trails and a dependency-free Node.js dashboard.
- Analysed historical transcription failures and manually corrected confirmed extraction issues.

## Verified local evidence

- **156 capture records across 23 dates:** 149 FOUND, 1 KEYWORD_ONLY and 6 NOT_FOUND
- **176 submission log rows:** 174 marked ok and 2 marked failed
- **6 larger-model fallback runs**, 4 review records and 3 manual corrections
- An interactive extraction regression run passed **14/14 cases**, but was not preserved as a reusable suite

FOUND is a workflow status, **not an accuracy measurement**. Submission flags are local records, not independently verified station acceptance, wins or production usage.

## Production boundary

The latest scheduled runs failed because the Whisper dependency was unavailable in the runtime. Dependency restoration, permanent tests, CI, replay prevention, health monitoring and a labelled accuracy benchmark remain future work. No hosted demo or production service is claimed.

## Confidentiality

Entrant details, the form identifier, recordings, transcripts, submission history, response dumps, credentials and machine-specific configuration remain private.
