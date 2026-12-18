# head-dump

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Follow the clues beyond the news page

The lab looks like a news site. One of its tags leads to API documentation, where a diagnostic operation exposes a heap snapshot. The documentation ties a routine-looking site to a much more sensitive capability.

## Why the snapshot mattered

A heap snapshot records objects held in an application’s memory for debugging. The downloadable diagnostic artifact in this lab contained the challenge secret. Its exposure crossed the application’s usual response boundary by making process data available as a file. [Node.js · Using Heap Snapshot](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot)

## What to verify in a real application

Keep heap capture behind an operator-only workflow and store generated snapshots with restricted access and retention. Verify that ordinary clients can neither trigger captures nor retrieve saved dumps. Review API documentation alongside deployed routes so that diagnostic capabilities are accounted for in the same access review.
