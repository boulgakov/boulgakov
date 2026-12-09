<p align="center">
  <img src="assets/banner.svg" alt="atelier boulgakov — agent harnesses · context engineering · evaluation" width="100%">
</p>

<p align="center">
  Independent research on <b>harnesses for AI agents</b>: how context is staged, what the model sees at each step, and how to measure the difference.
</p>

---

### Current work

| Project | What it is | Status |
|---|---|---|
| [**FirstDraft**](https://github.com/boulgakov/firstdraft) | A portable ICM planner that turns a first nonfiction book idea into a realistic, dated plan. Built for Clief Notes Comp #18. | 🟠 entered |

### Approach

Harnesses here follow the [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology-ICM-) (ICM): the folder structure *is* the orchestration. Numbered stages, one contract per stage, and outputs a human can review before the next step.

```
workspace/
├── CONTEXT.md          # what this workspace is for
├── stages/
│   ├── 01-intake/      # CONTEXT.md = stage contract · output/
│   ├── 02-context/
│   ├── 03-run/
│   └── 04-eval/
└── skills/             # reusable domain knowledge, in markdown
```

### Coming soon

Presentations and write-ups on harness design and evaluation are in preparation.

<sub>Research and builds from a home lab.</sub>
