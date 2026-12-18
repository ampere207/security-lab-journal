# head-dump

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## 1. Trace a visible link to the API documentation

The lab looks like a news site. One of its tags leads to API documentation, where a diagnostic operation exposes a heap snapshot. The documentation ties a routine-looking site to a much more sensitive capability.

## 2. Identify what the diagnostic artifact contained

A heap snapshot records objects held in an application’s memory for debugging. The downloadable diagnostic artifact in this lab contained the challenge secret. Its exposure crossed the application’s usual response boundary by making process data available as a file. [Node.js · Using Heap Snapshot](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot)

## 3. See what a local heap snapshot reveals

The exposed artifact was a snapshot of memory, so the data visible in it could go beyond anything deliberately shown by the news site. On a disposable local Node.js process, this example generates a snapshot containing a sample object.

```bash
node -e "globalThis.demo = { label: ['sample', 'data'].join('-') }; console.log(require('node:v8').writeHeapSnapshot('demo.heapsnapshot'))"
rg -o -m 1 'sample-data' demo.heapsnapshot
```

The first command prints the snapshot filename. The second prints the sample string found in it. This demonstrates why a snapshot needs the same access restrictions as the data held by the process that generated it. [Node.js · Using Heap Snapshot](https://nodejs.org/learn/diagnostics/memory/using-heap-snapshot)

## What to verify in a real application

Keep heap capture behind an operator-only workflow and store generated snapshots with restricted access and retention. Verify that ordinary clients can neither trigger captures nor retrieve saved dumps. Review API documentation alongside deployed routes so that diagnostic capabilities are accounted for in the same access review.
