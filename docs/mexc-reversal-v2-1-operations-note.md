# MEXC Reversal Confirmation v2.1 — operational note

## Purpose

This is a paper-only research update for the Exchange Monitoring Lab. It records the operational design of the current MEXC Reversal Confirmation v2.1 monitor. It does not place live orders, does not handle customer funds, and must not be read as a claim of future profitability.

## What changed

- Added a reversal-confirmation layer before a candidate becomes eligible for forward evaluation.
- Kept strategy auto-tuning disabled: parameters are frozen during the forward-test window.
- Added a dedicated price-path component to record marks and follow open paper positions.
- Added a forward monitor and an AI research summary component; both are read-only and feed evidence back to the paper workflow.
- Retained hard-stop blocking, cooldowns, and explicit rejection reasons for observability.

## Current operational snapshot

At the latest verified local health snapshot (2026-07-29 15:38 UTC):

- paper loop, price-path recorder, forward monitor, and AI research summary were marked running;
- database freshness was about 3 seconds;
- 3 paper positions were being tracked;
- automatic tuning was disabled.

## Evidence boundary

The current forward cohort is still small: 16 closed PASS signals out of a 60-signal target, with no BLOCK comparison cohort yet. The log reports an interim 75% win rate and 209.53 USDT net paper P&L, but this is not sufficient evidence of a trading edge because the comparison group is empty and the stopping rule has not been reached.

## Safety gates

1. This repository deliberately represents the workflow as PAPER / SHADOW research.
2. A candidate must pass deterministic filters and reversal confirmation before it is tracked.
3. A manager/researcher reviews results only after the pre-registered 60-signal target.
4. No live-capital decision follows from this note.

## Reproducibility checklist

- Capture the health JSON timestamp before interpreting a run.
- Keep data-source and strategy parameters versioned.
- Compare PASS and BLOCK only after both cohorts are sufficiently populated.
- Publish only sanitized research artifacts; never commit API keys, Telegram tokens, account details, or raw private logs.
