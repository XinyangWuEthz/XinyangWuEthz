# Xinyang Wu

**Software Engineer** · Applied AI & ML&nbsp;Systems<br>
Zürich · ETH Zürich MSc

I build LLM assistants for scientists at Miltenyi Biotec, where I work on retrieval, read-only tools and evaluation. I also maintain [citechunk](https://github.com/XinyangWuEthz/citechunk), a Python library that links document chunks back to their source sections.

With two collaborators, I design [post-training experiments for Qwen3.5-9B](https://xinyangwuethz.github.io/hiring-audit-results/) and [benchmark vLLM on GH200 GPUs](https://github.com/Stereotypes-in-LLMs/hiring_bias_mitigation_at/blob/main/docs/ACCEL_BENCH.md).

[Website](https://xinyangwuethz.github.io/) · [Notes](https://xinyangwuethz.github.io/notes/) · [CV](https://xinyangwuethz.github.io/Xinyang_Wu_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/xinyangwu) · [Email](mailto:xinyangwuethz@gmail.com)

<p align="center">
  <a href="https://xinyangwuethz.github.io/notes/llm-gateway-observability/"><img width="32%" src="https://raw.githubusercontent.com/XinyangWuEthz/XinyangWuEthz.github.io/911e0e2ba41754f1bd79b8bd4776ff50698ab54d/public/notes/grounded-assistant-weekday.webp" alt="Retrieval for a lab assistant. The letters kd circled in red inside weekday."></a>
  <a href="https://xinyangwuethz.github.io/notes/inference-changes-decisions/"><img width="32%" src="https://raw.githubusercontent.com/XinyangWuEthz/XinyangWuEthz.github.io/911e0e2ba41754f1bd79b8bd4776ff50698ab54d/public/notes/inference-1968-sprint.webp" alt="Model inference. Sprinters in a 1968 race with a red line across the track."></a>
  <a href="https://xinyangwuethz.github.io/notes/same-model-different-review-queue/"><img width="32%" src="https://raw.githubusercontent.com/XinyangWuEthz/XinyangWuEthz.github.io/911e0e2ba41754f1bd79b8bd4776ff50698ab54d/public/notes/review-queue-ink.webp" alt="Review queue simulation. A blue pen stroke above a row of black marks."></a>
</p>

### [When “kd” matched “weekday”](https://xinyangwuethz.github.io/notes/llm-gateway-observability/)

I replaced substring matching with token-based BM25. Our CI tests now check that `kd how to compute` retrieves the equation for the dissociation constant.

### [Did we serve the model we trained?](https://xinyangwuethz.github.io/notes/inference-changes-decisions/)

I found that our LoRA merge silently dropped the SFT weights when loading a DPO adapter. I reproduced the bug on a two-layer CPU model, fixed the merge order and added a [regression test](https://github.com/Stereotypes-in-LLMs/hiring_bias_mitigation_at/blob/a0a6352af367d482e8c7a779de0d6980d3b132d7/tests/test_merge.py#L37-L79).

### [Which cases reach a human first?](https://xinyangwuethz.github.io/notes/same-model-different-review-queue/)

In my [review-router](https://github.com/XinyangWuEthz/review-router) simulation, ranking by severity instead of arrival time led to about 54 more high-risk reviews per eight-hour shift, with no change in total reviews.
