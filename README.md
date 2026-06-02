<div align="center">
  <img src=NEX_logo.svg width="20%"/>
</div>

---

<div align="center">
🏠 <a href="https://nex.sii.edu.cn"><b>Home&nbspPage</b></a>&nbsp&nbsp | &nbsp&nbsp
🤗 <a href="https://hf.co/collections/nex-agi/nex-n2"><b>Model</b></a>&nbsp&nbsp | &nbsp&nbsp
🤗 <a href="[TODO: N2 dataset URL, e.g. https://huggingface.co/datasets/nex-agi/agent-sft]"><b>Data</b></a>&nbsp&nbsp | &nbsp&nbsp
📑 <a href="./Nex-N2-TechReport.pdf"><b>Tech&nbspReport</b></a>&nbsp&nbsp
</div>

# Nex-N2

**An agentic model with Agentic Thinking.**

Today, we are officially releasing and open-sourcing our next-generation model, **Nex-N2** — an agent model built for real-world productivity scenarios. With first-tier coding and agentic capabilities, Nex-N2 keeps driving complex, long-horizon tasks forward in real environments to deliver stable, end-to-end results.

Over the past year, a paradigm shift led by Vibe Coding and Harness Engineering has been redefining the limits of LLM agents. From dialogue, to reasoning, to agents that execute long-horizon tasks with environmental feedback, the tasks models must handle keep growing harder, the contexts longer, and the environments more realistic. The core of next-generation model competition is no longer *whether a model can think*, but whether it can reliably and efficiently turn thinking into actions that are executable, verifiable, and iterable.

Rather than treating reasoning, tool use, and environment execution as separate capabilities, Nex-N2 unifies them through an **Agentic Thinking** framework that connects requirement understanding, task planning, code implementation, environmental feedback, evaluation and debugging, and continuous iteration into a single closed loop. The framework has two parts:

- **Adaptive Thinking** lets the model decide on its own when to think and how deeply — executing simple actions quickly while reasoning thoroughly on critical decisions.
- **Coherent Thinking** carries one consistent reasoning paradigm across general reasoning and diverse agentic tasks, staying consistent across tasks and modalities to enable stable capability transfer.

<!-- TODO: replace with the Agentic Thinking framework diagram -->
<div align="center">
  <img src="./Nex-N2-agentic-thinking.png" width="80%"/>
</div>

Across real agentic workflows — agentic coding, deep research, tool calling, and terminal execution — Nex-N2 reaches first-tier performance, with substantial gains over the previous-generation Nex-N1 on multiple authoritative benchmarks. In real productivity scenarios such as OpenClaw one-person-company workflows, end-to-end game development, and web and multimodal generation, it likewise demonstrates outstanding usability, robustness, and stability.

## Open Source

In keeping with our commitment to open source, Nex-N2 is fully open-sourced starting today:

- **Project Home:** [TODO: project home URL]
- **Models:** [Hugging Face]([TODO: Hugging Face URL]) | [ModelScope]([TODO: ModelScope URL])
- **Online Demo:** [TODO: demo URL]
- **OpenRouter:** [TODO: OpenRouter URL]

We welcome developers and enterprises to integrate and try Nex-N2, and to share feedback with us via [TODO: issues / community / email].

## Performance

Nex-N2 is evaluated across a comprehensive suite of agentic, coding, web-search, and reasoning benchmarks against leading proprietary and open models. The Nex-N2 models consistently rank at or near the top across tool-using, web-search, and coding-heavy evaluations, showing strong readiness for real-world agent workflows.

<!-- TODO: replace with the Nex-N2 benchmark overview figure -->
![Nex-N2 Benchmark Overview](./Nex-N2-Benchmark-white.png)

<ul align="left" style="font-size:12px; color:#6c757d;">
  <li>Data points are sourced by default from the model’s official technical report or blog, as well as the benchmark’s official results. All other metrics were tested in strict compliance with the official standard evaluation framework.</li>
  <li>Results for Tau2-bench are derived via a weighted average.</li>
  <li>For SWE-verified-bench, test results are based on an internal scaffold built with OpenHands—using a 128k context length and 150 maximum steps—and represent the average of four runs.</li>
  <li>Terminal-Bench2 is evaluated using the official Terminus2 agent.</li>
</ul>

Nex-N2 ships in two variants — **Nex-N2-Mini** and **Nex-N2-Pro** — covering different latency and quality trade-offs. The table below reports their scores alongside leading proprietary and open models across our full evaluation suite.

| Benchmark | [GPT-5.5](https://openai.com/index/introducing-gpt-5-5/) | [Opus 4.7](https://www.anthropic.com/news/claude-opus-4-7) | [Kimi-K2.6](https://huggingface.co/moonshotai/Kimi-K2.6) | [GLM-5.1](https://huggingface.co/zai-org/GLM-5.1) | MiniMax M3 | [DeepSeek-V4-Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) | Qwen3.7-Max | **Nex-N2-Mini** | **Nex-N2-Pro** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TAU3 |  |  |  | 70.6 |  |  |  | 65.9 | 71.1 |
| WildClawBench | 58.2 | 62.2 |  | 48.2 |  | 43.7 |  | 47.7 | 53.5 |
| Toolathlon | 55.6 | 52.8 | 50 | 40.7 |  | 52.8 |  |  | 51.9 |
| BrowseComp | 84.4 | 73.9/78.4/79.8 | 83.2/86.3 | 68.0/79.3 | 83.5 | 83.4 |  | 74.1 | 83.7 |
| Wildsearch |  |  | 80.8 |  |  |  |  | 62 | 75.6 |
| [Terminal-Bench 2.1](https://www.tbench.ai/benchmarks/terminal-bench-2-1) | 83.4 | 66.1 |  | 58.7 | 66 | 67.9 |  | 60.7 | 75.3 |
| SWE-Bench Verified | 82.7 | 87.6 | 80.2 |  |  | 80.6 | 80.4 | 74.4 | 80.8 |
| SWE-Bench Pro | 58.6 | 64.3 | 58.6 |  | 59.0 | 55.4 | 60.6 |  | 58.8 |
| SWE Atlas QnA | 45.43 | 40.30 |  |  | 37.9 |  |  |  | 37.9 |
| SWE Atlas RF | 44.79 | 48.57 |  |  |  |  |  |  | 40 |
| SWE Atlas TW | 42.59 | 38.51 |  |  | 30.8 |  |  |  | 33.3 |
| [DeepSWE](https://www.together.ai/blog/deepswe) | 70 | 54 | 24 | 18 |  | 8 |  |  | 30 |
| GDPval | 1769 | 1753 | 1482 | 1535 | - | 1554 | 1546 |  | 1605 |
| IFEval |  |  | 94.5 | 94.5 |  | 91.9 | 94.3 | 89.1 | 94 |
| [GPQA Diamond](https://epoch.ai/benchmarks/gpqa-diamond) | 93.6 | 94.2 | 90.5 | 86.2 |  | 90.1 | 92.4 | 82.6 | 90.7 |
| Apex |  |  | 24.0 | 11.5 |  | 38.3 | 44.5 | 9.4 | 36.5 |
| mcp atlas | 75.3 | 77.3 | 66.6 |  | 74.2 | 73.6 | 76.4 |  |  |
| AIME26 |  |  | 96.4 |  |  |  |  |  |  |
| Live code bench v6 |  |  | 89.6 |  |  | 93.5 |  |  |  |
| Longbench V2 |  |  |  |  |  | 51.5 (Base) |  |  |  |
| HLE | 41.4 | 46.9 | 36.4 | 34.7 |  | 37.3 |  | 19.5 | 29.6 |

Nex-N2 demonstrates competitive performance across all evaluation scenarios, showing particularly strong results in practical coding and HTML generation tasks.

<!-- TODO: replace with the Nex-N2 coding/HTML evaluation figures -->
<div align="center">
  <img src="./coding-eval.png" width="80%"/>
  <div>Practical Coding Evaluation</div>
</div>

<div align="center">
  <img src="./html-eval.png" width="80%"/>
  <div>HTML Generation Evaluation</div>
</div>

Refer to <https://huggingface.co/datasets/nex-agi/coding-eval> and  <https://huggingface.co/datasets/nex-agi/html-eval> for more details.

## Usage

### Local Deployment

We recommend `sglang` for serving Nex-series models locally:

```bash
python -m sglang.launch_server --model-path /path/to/your/model
```

### Function Calling

Nex-series models support robust function-calling capabilities. To maximize the function-calling capabilities of the Nex-series models, we modified the tool parser of `qwen3_coder`, see: <https://github.com/sgl-project/sglang/pull/13411>. To enable this feature, simply add the `--tool-call-parser qwen3_coder` flag when launching the server:

```bash
python -m sglang.launch_server --model-path /path/to/your/model --tool-call-parser qwen3_coder
```

### Reasoning Parser

Nex-series models emit explicit reasoning traces. Add the `--reasoning-parser qwen3` flag to parse the reasoning content separately from the final response. It can be combined with the function-calling parser above:

```bash
python -m sglang.launch_server --model-path /path/to/your/model --tool-call-parser qwen3_coder --reasoning-parser qwen3
```
