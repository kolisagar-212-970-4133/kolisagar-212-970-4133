![Sagar Koli · Search evaluation and Java performance. A six-query RankLens comparison shows the candidate overtaking the baseline at the second result.](./retrieval.svg)

I build tools for developers who need to answer one question before shipping a change. **What got better, and what got worse?**

### [RankLens](https://github.com/kolisagar-212-970-4133/ranklens)　/　JavaScript

**Would you ship a search update if your AI assistant reads only the first result?** In the six-query demo above, the new ranking improves nDCG from 0.570 to 0.691 at three results. At one result, it drops from 0.500 to 0.333.

RankLens lets you inspect the queries behind those numbers in a browser and catch regressions from the command line.

[**Try the live demo ↗**](https://kolisagar-212-970-4133.github.io/ranklens/) · [Explore the sample](https://github.com/kolisagar-212-970-4133/ranklens#try-a-counterexample) · [Scoring logic](https://github.com/kolisagar-212-970-4133/ranklens/blob/main/metrics.mjs) · [Tests](https://github.com/kolisagar-212-970-4133/ranklens/blob/main/test.mjs)

### [TraceFold](https://github.com/kolisagar-212-970-4133/tracefold)　/　Java 21

**Where did the JVM spend more of its time?** TraceFold compares two Java Flight Recorder files locally. It shows which methods gained or lost the largest share of execution samples, even when the recordings contain different numbers of samples.

Try it with the included workload, which switches between two hot loops. No production recordings needed.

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
