![Sagar Koli — Software Engineer](./assets/banner.jpg)

<p align="center"><strong>Pune, India</strong>　 ·　 <a href="https://kolisagar-212-970-4133.github.io/ranklens/">Live search demo ↗</a>　 ·　 <a href="https://github.com/kolisagar-212-970-4133/tracefold">Java profiler</a>　 ·　 <a href="https://www.linkedin.com/in/sagar-koli-87a62a157/">LinkedIn ↗</a></p>

## What changed when we shipped the new version?

I build developer tools that make it easier to spot a search regression or track down a change in JVM performance.

<a href="https://kolisagar-212-970-4133.github.io/ranklens/"><img width="49%" src="./assets/ranklens.svg" alt="RankLens demo — the candidate overtakes the baseline at depth two"></a> <a href="https://github.com/kolisagar-212-970-4133/tracefold#reproduce-a-hot-loop-change"><img width="49%" src="./assets/tracefold.svg" alt="TraceFold demo — rotate accounted for all 505 samples before the change. Afterward, multiply accounted for 97.18% of 532 samples."></a>

### [RankLens](https://github.com/kolisagar-212-970-4133/ranklens)　/　JavaScript

**Would you ship a search update if your AI assistant reads only the first result?** In this six-query demo, the new ranking improves nDCG from 0.570 to 0.691 at three results. At one result, it drops from 0.500 to 0.333.

RankLens lets you inspect the queries behind those numbers in a browser and catch regressions from the command line.

[**Try the live demo ↗**](https://kolisagar-212-970-4133.github.io/ranklens/) · [Explore the sample](https://github.com/kolisagar-212-970-4133/ranklens#try-a-counterexample) · [Scoring logic](https://github.com/kolisagar-212-970-4133/ranklens/blob/main/metrics.mjs) · [Tests](https://github.com/kolisagar-212-970-4133/ranklens/blob/main/test.mjs)

### [TraceFold](https://github.com/kolisagar-212-970-4133/tracefold)　/　Java 21

**Where did the JVM spend more of its time?** TraceFold compares two Java Flight Recorder files locally. It shows which methods gained or lost the largest share of execution samples, even when the recordings contain different numbers of samples.

In one run of the included workload, `rotate` accounted for all 505 samples in the first recording. In the second, `multiply` accounted for 517 of 532. Sample counts vary by run.

[Run the comparison](https://github.com/kolisagar-212-970-4133/tracefold#reproduce-a-hot-loop-change) · [Profiler code](https://github.com/kolisagar-212-970-4133/tracefold/blob/main/TraceFold.java) · [Demo workload](https://github.com/kolisagar-212-970-4133/tracefold/blob/main/Workload.java)

### Open source　/　ML.js

Five AI-assisted pull requests with regression tests. Each link leads to the code, test cases and current review status.

| Pull request | What the proposed fix addresses |
| --- | --- |
| [Matrix #232](https://github.com/mljs/matrix/pull/232) | Check pivot columns correctly in tall and wide matrices. |
| [K-means #24](https://github.com/mljs/kmeans/pull/24) | Preserve earlier cluster assignments when the generator advances. |
| [Distance #33](https://github.com/mljs/distance/pull/33) | Keep Canberra distance finite for shared zeros and opposite signs. |
| [KNN #20](https://github.com/mljs/knn/pull/20) | Count numeric and string class labels separately. |
| [Confusion Matrix #18](https://github.com/mljs/confusion-matrix/pull/18) | Reject inconsistent row lengths before they corrupt classification metrics. |

---

**Open to developer roles and paid projects** in Java, JavaScript, AI search evaluation and performance tooling. For a bug or feature idea, open an issue in [RankLens](https://github.com/kolisagar-212-970-4133/ranklens/issues) or [TraceFold](https://github.com/kolisagar-212-970-4133/tracefold/issues) with a small, reproducible example.
