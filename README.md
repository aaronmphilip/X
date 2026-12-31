# X Growth System

An interactive field guide for creators exploring how posts reach readers on X. It pairs notes on ranking and distribution with a daily checklist.

[Entry point](./index.html) · [Commit history](https://github.com/aaronmphilip/X/commits/main/)

## How it works today

```mermaid
flowchart LR
    A[Overview] --> B[Ranking notes]
    A --> C[Growth plan]
    C --> D[Daily checklist]
    D --> E[Browser storage]
    classDef start fill:#153453,color:#ffffff,stroke:#49789c
    class A start
```

| File | Role |
| --- | --- |
| [index.html](./index.html) | Guide, signal explanations and playbook |
| [script.js](./script.js) | Audience tiers, tasks and saved checklist state |
| [style.css](./style.css) | Navigation, typography and responsive presentation |

Treat scoring weights, thresholds and growth tactics as hypotheses. This guide has no live view of the production ranking system.

## Walkthrough

Open `index.html`, choose **Daily Checklist** and tick one item. Reload in the same browser to inspect the saved state. The checklist uses the `xgrowth_checklist` storage key.

## Proposed next steps

- [ ] Attach dated source references to each ranking claim and flag estimates.
- [ ] Add a weekly experiment log with an audience baseline, a single change and an observed outcome.
- [ ] Support checklist export and restore across devices.
