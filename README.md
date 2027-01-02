<h1 align="center">Awesome Weight-Space Programming</h1>

<p align="center">
  <em>A curated, verified, daily-updated list of papers on reading, editing, and writing the weights of neural networks directly.</em>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome" /></a>
  <a href="#contents"><img src="https://img.shields.io/badge/papers-470-0B6E99?style=flat-square" alt="470 papers" /></a>
  <a href="https://github.com/eladb3/awesome-weight-space-programming/commits/main"><img src="https://img.shields.io/github/last-commit/eladb3/awesome-weight-space-programming?style=flat-square&logo=github&label=updated" alt="Last update" /></a>
  <a href="https://github.com/eladb3/awesome-weight-space-programming/stargazers"><img src="https://img.shields.io/github/stars/eladb3/awesome-weight-space-programming?style=flat-square&logo=github" alt="GitHub stars" /></a>
  <a href="https://github.com/eladb3/awesome-weight-space-programming/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/eladb3/awesome-weight-space-programming/check.yml?branch=main&style=flat-square&label=check" alt="Check" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0-lightgrey?style=flat-square" alt="CC0 license" /></a>
</p>

<p align="center">
  <sub>
    <a href="#start-here">Start Here</a> ·
    <a href="#weight-space-programming">Weight-Space Programming</a> ·
    <a href="#foundations-and-related-areas">Foundations and Related Areas</a> ·
    <a href="#resources">Resources</a> ·
    <a href="CONTRIBUTING.md">Contribute</a>
  </sub>
</p>

**Weight-space programming (WSP)** is the practice of having a language model or agent work on a neural network's weights directly: *read* them to say what the network does, *edit* them to fix a failure or change a behaviour, or *write* them from scratch from a specification. It is guided by a goal stated in natural language instead of by gradient descent on data. The term was introduced by Takehi, Teoh, Zhang and Khattab in ["Sparks of Weight-Space Programming"](https://rikiyat.github.io/blog/weight-space-programming/) (MIT CSAIL, November 2026). Within weeks it was followed by replications, critiques, benchmarks, security studies, and applications from robotics to medicine.

The list has three parts:

- **[Weight-Space Programming](#weight-space-programming)**: the papers on LLMs and agents reading, editing, and writing weights.
- **[Foundations and Related Areas](#foundations-and-related-areas)**: older lines of work that already treat weights as something to compute, compose, learn from, or read. These are model and knowledge editing (ROME, MEMIT, MEND and successors), task arithmetic and model merging, weight-space learning, weight generation (hypernetworks, diffusion over weights, text-to-LoRA), and weight-based interpretability.
- **[Resources](#resources)**: benchmarks, datasets, tools, model zoos, and surveys.

Out of scope: ordinary fine-tuning, parameter-efficient fine-tuning that is only a training recipe, activation steering with no weight change, and pruning or quantization unless the paper is about weight-space structure.

Entries are sorted newest first within each section. Every entry has been checked against its arXiv or publisher page.

<a id="start-here"></a>
## 🚀 Start Here

**470 papers** · **169** on weight-space programming itself · **239** with code. Publication dates are those of the first public version, usually arXiv v1. Citation counts are from [Semantic Scholar](https://www.semanticscholar.org/), updated 2027-01-02.

### 🔥 Most-cited weight-space programming papers

| Paper | Section | Published | Citations |
|---|---|---|---:|
| [Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) | [Self-Editing Models](#self-editing-models) | 2025-06-12 | 144 |
| [Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-11-06 | 40 |
| [Learning to Interpret Weight Differences in Language Models](https://arxiv.org/abs/2510.05092) | [Reading Weights](#reading-weights) | 2025-10-06 | 32 |
| [Can an LLM Actually Reason and Program about Neural Network's Weights or is it just memorization on steroids? Exploring "Weight-Space Programming"](https://arxiv.org/abs/2611.08070) | [Replications, Critiques and Alternatives](#replications-critiques-and-alternatives) | 2026-11-05 | 28 |
| [Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers](https://arxiv.org/abs/2611.21449) | [Replications, Critiques and Alternatives](#replications-critiques-and-alternatives) | 2026-11-16 | 24 |
| [WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476) | [Adding Capabilities to Trained Models](#adding-capabilities-to-trained-models) | 2026-11-19 | 23 |
| [Can LLMs Debug Robots by Editing Their Weights?](https://arxiv.org/abs/2611.09376) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-11-06 | 23 |
| [WeightLoop: Weight-Space Programming with Experimental Feedback](https://arxiv.org/abs/2611.07319) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-11-05 | 19 |
| [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) | [Self-Editing Models](#self-editing-models) | 2026-11-16 | 17 |
| [Weight-space programming for auditing clinical decision networks](https://arxiv.org/abs/2611.05341) | [Reading Weights](#reading-weights) | 2026-11-03 | 17 |

### 🆕 Newest weight-space programming papers

| Paper | Section | Published | Citations |
|---|---|---|---:|
| [Neural Space Programming: Compiling Natural Language into Biological Neural System](https://arxiv.org/abs/2612.50985) | [Writing Weights from Scratch](#writing-weights-from-scratch) | 2026-12-31 | – |
| [WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems](https://arxiv.org/abs/2612.50459) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-12-31 | – |
| [Evaluating Direct Weight Editing for On-Device Dialogue Generation](https://arxiv.org/abs/2612.49590) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-12-31 | – |
| [A Systematic Study into Weight-Space Programming](https://arxiv.org/abs/2612.48142) | [Replications, Critiques and Alternatives](#replications-critiques-and-alternatives) | 2026-12-30 | 0 |
| [One Inference, Two Uses: When LLM-Based Bias Repair in Federated Learning Leaks Client Label Distributions](https://arxiv.org/abs/2612.47906) | [Security](#security) | 2026-12-30 | 0 |
| [Weight-Space Programming as Compilation](https://arxiv.org/abs/2612.46094) | [Replications, Critiques and Alternatives](#replications-critiques-and-alternatives) | 2026-12-29 | 0 |
| [V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming](https://arxiv.org/abs/2612.46069) | [Writing Weights from Scratch](#writing-weights-from-scratch) | 2026-12-29 | 0 |
| [Self-Editing of Small Open-Weight Language Models with Trial Forward Passes](https://arxiv.org/abs/2612.45929) | [Self-Editing Models](#self-editing-models) | 2026-12-29 | 0 |
| [Evaluating Fluency and Knowledge Transfer in LLM Weight Editing](https://arxiv.org/abs/2612.45923) | [Editing and Repairing Models](#editing-and-repairing-models) | 2026-12-29 | 0 |
| [Can Large Language Models Directly Construct Neural Robot Policies?](https://arxiv.org/abs/2612.45610) | [Writing Weights from Scratch](#writing-weights-from-scratch) | 2026-12-28 | 0 |

<a id="contents"></a>
## 📚 Contents

| Section | Papers |
|---|---:|
| **[🧠 Weight-Space Programming](#weight-space-programming)** | **169** |
| &emsp;[Reading Weights](#reading-weights) | 13 |
| &emsp;[Editing and Repairing Models](#editing-and-repairing-models) | 64 |
| &emsp;[Adding Capabilities to Trained Models](#adding-capabilities-to-trained-models) | 6 |
| &emsp;[Writing Weights from Scratch](#writing-weights-from-scratch) | 28 |
| &emsp;[Self-Editing Models](#self-editing-models) | 10 |
| &emsp;[Replications, Critiques and Alternatives](#replications-critiques-and-alternatives) | 36 |
| &emsp;[Security](#security) | 12 |
| **[🧱 Foundations and Related Areas](#foundations-and-related-areas)** | **261** |
| &emsp;[Model and Knowledge Editing](#model-and-knowledge-editing) | 58 |
| &emsp;[Analyses of Weight Edits](#analyses-of-weight-edits) | 29 |
| &emsp;[Task Vectors, Task Arithmetic and Model Merging](#task-vectors-task-arithmetic-and-model-merging) | 58 |
| &emsp;[Weight-Space Learning](#weight-space-learning) | 45 |
| &emsp;[Weight Generation](#weight-generation) | 41 |
| &emsp;[Weight-Based Interpretability](#weight-based-interpretability) | 30 |
| **[🧰 Resources](#resources)** | **40** |
| &emsp;[Benchmarks, Datasets, Tools and Model Zoos](#benchmarks-datasets-tools-and-model-zoos) | 32 |
| &emsp;[Surveys and Position Papers](#surveys-and-position-papers) | 8 |

<a id="weight-space-programming"></a>
## 🧠 Weight-Space Programming

> Language models and agents that read, edit, or write the weights of other networks (or their own) directly, guided by a goal in natural language rather than by gradient descent.

<a id="reading-weights"></a>
### Reading Weights (13)

*Models that inspect another network's weights or weight diffs and say what the network does.*

- **[Just Look at the Weights: Auditing LoRA Adapters Without Running the Model](https://arxiv.org/abs/2612.41691)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41691-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41691) [![Code](https://img.shields.io/badge/Code-available-success?style=flat-square)](https://osf.io/e74jn/)<br>
  <sub>*Yosef Sokol* · 2026-12-25 · 0 citations</sub><br>
  Gives an LLM auditor only the words that a LoRA update promotes most, and shows this often reveals a hidden behaviour's subject but less reliably its direction.

- **[An Autonomous Discovery Agent for Detecting Text-to-Image Entity Hallucination in Weight Space](https://arxiv.org/abs/2612.43164)** [![arXiv](https://img.shields.io/badge/arXiv-2612.43164-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.43164)<br>
  <sub>*Zixuan Qin et al.* · 2026-12-23 · 0 citations</sub><br>
  Agents turn what they find in a text-to-image model's weights into detectors that predict which entities it will draw wrongly, some from static weight analysis alone.

- **[What Language Model Agents Can Infer from the Weights of DNA and Protein Models](https://arxiv.org/abs/2612.39780)** [![arXiv](https://img.shields.io/badge/arXiv-2612.39780-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.39780)<br>
  <sub>*Charalampos Koilakos et al.* · 2026-12-23 · 0 citations</sub><br>
  Extends agentic weight reading to biological sequence models, scrambling weights without changing function to separate what an agent learns from the weights from what it owes to reference labels or prior knowledge.

- **[LLMs can discover symbolic features by looking at the weights of trained neural networks](https://arxiv.org/abs/2612.24624)** [![arXiv](https://img.shields.io/badge/arXiv-2612.24624-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.24624)<br>
  <sub>*Sebastian Johann Wetzel et al.* · 2026-12-15 · 0 citations</sub><br>
  Tests weight reading on networks with known physics answers: given only weights and activation functions, an LLM with numerical tools recovers decision boundaries, invariants and conserved quantities, and fails when several features interplay.

- **[Weight Space Reasoning: Reading and Writing Weights of Computer Vision Models](https://arxiv.org/abs/2612.13259)** [![arXiv](https://img.shields.io/badge/arXiv-2612.13259-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.13259)<br>
  <sub>*Moritz Grävinghoff et al.* · 2026-12-08 · 2 citations</sub><br>
  Bridges weight-space learning and WSP by prompting off-the-shelf LLMs with compact weight statistics to predict a vision model's accuracy, hyperparameters and training data, and to generate small working classifiers.

- **[Can an LLM Find a Backdoor by Reading a Model's Weights? Reviewing Finetuned Updates from a One-Page Summary of the Weight Change](https://arxiv.org/abs/2611.35561)** [![arXiv](https://img.shields.io/badge/arXiv-2611.35561-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.35561)<br>
  <sub>*Fatih Bulut* · 2026-11-26 · 4 citations</sub><br>
  Tests whether an LLM can audit a fine-tuned update from a vocabulary projection of its weight diff alone, catching most full-finetune backdoors without running the model but none hidden in LoRA adapters.

- **[Reading, Writing and Repairing Game-Theoretic Policies in Weight Space](https://arxiv.org/abs/2611.31979)** [![arXiv](https://img.shields.io/badge/arXiv-2611.31979-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.31979)<br>
  <sub>*Ancil Crayton* · 2026-11-24 · 1 citation</sub><br>
  Uses small recurrent policies with exactly checkable answers to separate how well a mid-size open LLM reads, writes and repairs weights, finding reading and writing reliable but repair weak.

- **[Auto Weight-Space Programming](https://atharva-naik.github.io/blog/awsp/)** [![Blog post (atharva-naik.github.io)](https://img.shields.io/badge/Blog_post_%28atharva--naik.github.io%29-orange?style=flat-square)](https://atharva-naik.github.io/blog/awsp/) [![Code](https://img.shields.io/github/stars/atharva-naik/auto-weight-space-programming?style=flat-square&logo=github&label=Code)](https://github.com/atharva-naik/auto-weight-space-programming)<br>
  <sub>*Atharva Naik et al.* · 2026-11-13</sub><br>
  A blog series on training a model to read and eventually write its own weights, whose first part fine-tunes Qwen3.5-4B to recognize what its own unseen neurons promote straight from their raw numbers.

- **[From LoRA to Language: Recovering Skill Documents from Adapters](https://arxiv.org/abs/2611.09454)** [![arXiv](https://img.shields.io/badge/arXiv-2611.09454-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.09454)<br>
  <sub>*Saranya Dintakurthy Swadha et al.* · 2026-11-06 · 1 citation</sub><br>
  Tries to recover the skill document that a LoRA adapter was compiled from, comparing weights-only readers with agents that run or diff the adapter.

- **[Weight-space programming for auditing clinical decision networks](https://arxiv.org/abs/2611.05341)** [![arXiv](https://img.shields.io/badge/arXiv-2611.05341-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.05341) [![Code](https://img.shields.io/github/stars/hnusrat1/weightspace-rt?style=flat-square&logo=github&label=Code)](https://github.com/hnusrat1/weightspace-rt)<br>
  <sub>*Humza Nusrat and Omar Nusrat* · 2026-11-03 · 17 citations</sub><br>
  An LLM audits clinical decision networks from their weights alone and repairs a hidden shortcut by changing a handful of parameters.

- **[Weight Oracles: Reading Neural Network Weights with Language Models](https://arxiv.org/abs/2610.07334)** [![NeurIPS 2026 Workshop](https://img.shields.io/badge/NeurIPS_2026_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2610.07334)<br>
  <sub>*Krishna Kabra et al.* · 2026-10-05 · 17 citations</sub><br>
  Fine-tunes LLMs to read another network's raw weights as tokens and answer diagnostic questions about it, such as whether it contains a backdoor.

- **[Imprint Reader: From Weight-Update Readout to Behavioral Intervention](https://arxiv.org/abs/2609.35261)** [![arXiv](https://img.shields.io/badge/arXiv-2609.35261-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.35261)<br>
  <sub>*Guanxu Chen et al.* · 2026-09-28 · 0 citations</sub><br>
  Trains a reader model that takes a frozen weight update as input and describes in words what it taught, then reuses the reader's gradients to select and prune weight-update coordinates toward a stated behavior.

- **[Learning to Interpret Weight Differences in Language Models](https://arxiv.org/abs/2510.05092)** [![arXiv](https://img.shields.io/badge/arXiv-2510.05092-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.05092) [![Code](https://img.shields.io/github/stars/Aviously/diff-interpretation-tuning?style=flat-square&logo=github&label=Code)](https://github.com/Aviously/diff-interpretation-tuning)<br>
  <sub>*Avichal Goel et al.* · 2025-10-06 · 32 citations</sub><br>
  Trains a model to describe its own fine-tuning weight diff in natural language, exposing hidden behaviours and new knowledge from weights alone.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="editing-and-repairing-models"></a>
### Editing and Repairing Models (64)

*An LLM or agent changes an existing network's weights to fix a failure or change a behaviour.*

- **[WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems](https://arxiv.org/abs/2612.50459)** [![arXiv](https://img.shields.io/badge/arXiv-2612.50459-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.50459)<br>
  <sub>*Hongxu Ma et al.* · 2026-12-31</sub><br>
  Separates being able to shift a recommender's preferences by weight edits from being able to control how far they shift, and gives the editing LLM explicit principles and a critic to close that gap without data or forward passes.

- **[Evaluating Direct Weight Editing for On-Device Dialogue Generation](https://arxiv.org/abs/2612.49590)** [![arXiv](https://img.shields.io/badge/arXiv-2612.49590-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.49590)<br>
  <sub>*Yehudhah Kennedy Rodríguez Morán et al.* · 2026-12-31</sub><br>
  Tests gradient-free weight edits, made with coding agents, on a quantized model running offline on a phone, where they improve action choice under the full prompt but cannot stand in for instructions removed from it.

- **[Evaluating Fluency and Knowledge Transfer in LLM Weight Editing](https://arxiv.org/abs/2612.45923)** [![arXiv](https://img.shields.io/badge/arXiv-2612.45923-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.45923)<br>
  <sub>*Navapat Nananukul and Mayank Kejriwal* · 2026-12-29 · 0 citations</sub><br>
  Asks whether agent-written edits can improve general fluency rather than one task, and finds that perplexity gains on WikiText-2 do not carry over to other text, math, science or reasoning.

- **[Agentic Weight Programming: Gradient-Free Fine-Tuning that Learns New Tasks While Preserving Safety](https://arxiv.org/abs/2612.44735)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44735-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44735)<br>
  <sub>*Peng Zhang et al.* · 2026-12-28 · 0 citations</sub><br>
  Puts a harm-control penalty into an agent's gradient-free weight edits, so a model learns a new task where ordinary LoRA fine-tuning often erodes its safety.

- **[Forget as if Never Learned: LLM Unlearning by Agentic Weight Programming](https://arxiv.org/abs/2612.44693)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44693-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44693)<br>
  <sub>*Peng Zhang et al.* · 2026-12-28 · 1 citation</sub><br>
  Gives an agent a per-fact stopping target for unlearning, and its hand-coded weight edits track a retrained model fact by fact more closely than trained unlearning methods.

- **[Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations](https://arxiv.org/abs/2612.44284)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44284-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44284) [![Code](https://img.shields.io/github/stars/lizhuangzi/WSPSR?style=flat-square&logo=github&label=Code)](https://github.com/lizhuangzi/WSPSR)<br>
  <sub>*Zhuangzi Li and Xu Gong* · 2026-12-28 · 0 citations</sub><br>
  The LLM writes its diagnosis of an unknown camera pipeline as runnable code and derives the weight edit from it, so the reason for the edit can be checked separately from its result.

- **[When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44245-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44245)<br>
  <sub>*Yutao Sun et al.* · 2026-12-28 · 0 citations</sub><br>
  Maps where coding agents' weight edits pay off, repairing damaged RL runs and enforcing output format, and traces much of an earlier reasoning gain to a repetition fix.

- **[Weight-Space Programming for Cross-Species Aging Clocks: Plato-Inspired Alignment and Pareto Trade-offs in Single-Cell Foundation Models](https://arxiv.org/abs/2612.41682)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41682-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41682)<br>
  <sub>*Mohammad Aman Ullah Al Amin and Hong Qin* · 2026-12-25 · 0 citations</sub><br>
  Folds cross-species alignment maps into single-cell model weights under strict limits on lost human accuracy, and reports how often any edit is eligible at all.

- **[WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models](https://arxiv.org/abs/2612.41035)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41035-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41035) [![Code](https://img.shields.io/github/stars/dsba-lab/WSP4VLA?style=flat-square&logo=github&label=Code)](https://github.com/dsba-lab/WSP4VLA)<br>
  <sub>*Hankyeol Kim et al.* · 2026-12-24 · 0 citations</sub><br>
  Separates reusing an LLM-written editing program from reusing the weight update it produced on robot policies, finding that rerunning the program per task helps under camera rotation while a shared update may not, and can cost clean-image skills.

- **[Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs](https://arxiv.org/abs/2612.40244)** [![arXiv](https://img.shields.io/badge/arXiv-2612.40244-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.40244)<br>
  <sub>*Xiangtao Meng et al.* · 2026-12-24 · 0 citations</sub><br>
  An LLM agent tests competing mechanistic hypotheses to find selective weight edits that restore safety lost in benign fine-tuning while keeping nearly all of the task gains.

- **[Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502)** [![arXiv](https://img.shields.io/badge/arXiv-2612.37502-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.37502)<br>
  <sub>*Fabio Giampaolo et al.* · 2026-12-22 · 0 citations</sub><br>
  Separates finding the right weights from deciding how hard to change them: agents reliably locate a planted association but usually misjudge the edit when only part of it should be forgotten.

- **[ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32829-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32829)<br>
  <sub>*Erenkai Zhu et al.* · 2026-12-20 · 1 citation</sub><br>
  Turns ad-hoc agent repairs into an audited procedure: check that an edit is needed, compile the fix into a few self-gated MLP neurons, and release it only if capability floors hold, tested on models up to 31B.

- **[Weight-Space Model Pruning](https://arxiv.org/abs/2612.32566)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32566-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32566)<br>
  <sub>*Shreyas Fadnavis et al.* · 2026-12-19 · 0 citations</sub><br>
  Lets an LLM agent choose a different closed-form compression edit for each layer after reading its weights and activations, so pruning becomes a weight-programming task scored on a sealed test set.

- **[From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift](https://arxiv.org/abs/2612.31817)** [![arXiv](https://img.shields.io/badge/arXiv-2612.31817-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.31817) [![Code](https://img.shields.io/github/stars/SoheylM/ccf-lora?style=flat-square&logo=github&label=Code)](https://github.com/SoheylM/ccf-lora)<br>
  <sub>*Soheyl Massoudi et al.* · 2026-12-19 · 0 citations</sub><br>
  Finds that independent weight-editing agents converge on the same fix for LoRA drift, and distills it into a closed-form filter that needs no agent, an example of WSP used to discover an algorithm.

- **[ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing](https://arxiv.org/abs/2612.30834)** [![arXiv](https://img.shields.io/badge/arXiv-2612.30834-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.30834) [![Code](https://img.shields.io/github/stars/ManiCycle/manicycle?style=flat-square&logo=github&label=Code)](https://github.com/ManiCycle/manicycle)<br>
  <sub>*Guangqi Jiang et al.* · 2026-12-18 · 0 citations</sub><br>
  Puts weight edits and targeted fine-tuning side by side as options a coding agent picks between when a robot policy fails, with real-hardware gains such as cup handover rising from 15% to 77% after an edit.

- **[WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them](https://arxiv.org/abs/2612.21440)** [![arXiv](https://img.shields.io/badge/arXiv-2612.21440-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.21440)<br>
  <sub>*Jia Luo and Jiaqi Bai* · 2026-12-14 · 0 citations</sub><br>
  Pairs agent-written weight-edit programs with a learned differentiable world model that ranks them in imagination and refines them by gradients, to port locomotion and manipulation policies to changed robots, with honest negative results.

- **[MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models](https://arxiv.org/abs/2612.20369)** [![arXiv](https://img.shields.io/badge/arXiv-2612.20369-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.20369)<br>
  <sub>*Dengzhe Hou and Kazunori D Yamada* · 2026-12-13 · 0 citations</sub><br>
  Lets agent-written patches change a model's architecture as well as its weights, or abstain, and shows with a 23-task benchmark that some failures lie outside what weight-only edits can reach.

- **[Weight-Space Programming for Autonomous Driving: From Benchmarks to a Real Car](https://arxiv.org/abs/2612.19363)** [![arXiv](https://img.shields.io/badge/arXiv-2612.19363-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.19363)<br>
  <sub>*Bhanuteja Vadlamudi et al.* · 2026-12-11 · 0 citations</sub><br>
  Applies agent weight editing to end-to-end and vision-language driving planners in open loop, closed loop and on a model car, and maps when edits transfer across traffic conditions and when they do not.

- **[Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers](https://arxiv.org/abs/2612.17823)** [![arXiv](https://img.shields.io/badge/arXiv-2612.17823-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.17823)<br>
  <sub>*Adam Mastalerz et al.* · 2026-12-11 · 0 citations</sub><br>
  An unprompted agent spots that never-seen token rows in classifier embedding tables still hold random init values and overwrites them, matching UNK-token retraining, with a scaling study of where such input-layer repairs stop paying off.

- **[Sim-to-Real Policy Repair using Weight-Space Programming](https://arxiv.org/abs/2612.17806)** [![arXiv](https://img.shields.io/badge/arXiv-2612.17806-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.17806)<br>
  <sub>*Minahil Raza et al.* · 2026-12-11 · 1 citation</sub><br>
  Takes LLM weight editing onto a physical robot: from a few logged sim and real rollouts the LLM diagnoses which policy pathways broke under the dynamics shift and patches them, beating fine-tuning at equal rollout budget on a Spot.

- **[Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706)** [![arXiv](https://img.shields.io/badge/arXiv-2612.16706-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.16706)<br>
  <sub>*Zirui Li et al.* · 2026-12-10 · 3 citations</sub><br>
  Pairs gradient LoRA learning with an agent-written gating program over the adapter weights, so a VLA policy picks up new tasks while most of the forgetting of old ones is undone.

- **[UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming](https://arxiv.org/abs/2612.16657)** [![arXiv](https://img.shields.io/badge/arXiv-2612.16657-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.16657)<br>
  <sub>*Ashutosh Ranjan et al.* · 2026-12-10 · 2 citations</sub><br>
  Lets an LLM editor write and refine weight-editing programs for concept erasure in Stable Diffusion, and catalogues where the discovered edits land and which shortcuts they exploit.

- **[DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)** [![arXiv](https://img.shields.io/badge/arXiv-2612.16385-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.16385)<br>
  <sub>*Zirui Li et al.* · 2026-12-10 · 2 citations</sub><br>
  Brings agent-driven weight repair to end-to-end driving, where an LLM rewires a dead neuron of a frozen CARLA policy into a cut-in detector that triggers braking, and the fix generalizes to unseen towns.

- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://arxiv.org/abs/2612.14947)** [![arXiv](https://img.shields.io/badge/arXiv-2612.14947-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.14947) [![Code](https://img.shields.io/github/stars/FabSchmeiss/FromDiagnosisToRepair?style=flat-square&logo=github&label=Code)](https://github.com/FabSchmeiss/FromDiagnosisToRepair)<br>
  <sub>*Fabian Schmeisser et al.* · 2026-12-09 · 6 citations</sub><br>
  Tests a frontier LLM and three open models at gradient-free repair of faulty and class-imbalanced MNIST classifiers, finding the accepted fixes land almost entirely in the output layer and roughly match targeted fine-tuning.

- **[Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417)** [![arXiv](https://img.shields.io/badge/arXiv-2612.14417-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.14417)<br>
  <sub>*Sungmin Cho et al.* · 2026-12-09 · 1 citation</sub><br>
  Lets the reasoning half of a dual-system robot rewrite the weights of its deployed locomotion controller on the fly, recovering from unseen sensor and actuator faults in 30 of 32 cases where gradient fine-tuning mostly fails.

- **[AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289)** [![arXiv](https://img.shields.io/badge/arXiv-2612.12289-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.12289) [![Code](https://img.shields.io/github/stars/jasoon-chen/AgentMimic?style=flat-square&logo=github&label=Code)](https://github.com/jasoon-chen/AgentMimic)<br>
  <sub>*Jason Chen et al.* · 2026-12-08 · 2 citations</sub><br>
  A team of LLM agents studies a humanoid tracking policy in simulation and edits its weights to move it to a robot with a different body, replacing retraining with validated real-world transfer.

- **[Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs](https://arxiv.org/abs/2612.11187)** [![arXiv](https://img.shields.io/badge/arXiv-2612.11187-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.11187) [![Code](https://img.shields.io/github/stars/AGI-2030/WSP-Weather?style=flat-square&logo=github&label=Code)](https://github.com/AGI-2030/WSP-Weather)<br>
  <sub>*Xiang Zheng and Ning Xu* · 2026-12-07 · 1 citation</sub><br>
  Takes agent-driven weight repair to scientific models, with LLM agents localizing drift mechanisms inside frozen weather emulators and writing physically screened edits that stabilize year-long rollouts.

- **[Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458)** [![arXiv](https://img.shields.io/badge/arXiv-2612.10458-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.10458)<br>
  <sub>*Denis Koterov et al.* · 2026-12-07 · 2 citations</sub><br>
  Extends weight-space programming to a closed-loop VLA policy, where git-tracked agent patches fix calibration errors but fail to add behaviours absent from the network, marking where weight edits stop working.

- **[Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434)** [![arXiv](https://img.shields.io/badge/arXiv-2612.05434-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.05434) [![Code](https://img.shields.io/github/stars/aishaajmal-sydney/weights2fix?style=flat-square&logo=github&label=Code)](https://github.com/aishaajmal-sydney/weights2fix)<br>
  <sub>*Aisha Ajmal et al.* · 2026-12-03 · 2 citations</sub><br>
  Applies an LLM weight-editing agent to field maintenance of civil-infrastructure segmentation networks, repairing corrupted, compressed and domain-shifted models in a sandbox that logs and replays every edit, and benchmarks it against rule-based repair and equal-budget random search.

- **[PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks](https://arxiv.org/abs/2612.02938)** [![arXiv](https://img.shields.io/badge/arXiv-2612.02938-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.02938)<br>
  <sub>*Masayuki Shimoda* · 2026-12-02 · 0 citations</sub><br>
  Brings LLM-driven weight editing to network operations, where an LLM refines a trained graph-transformer routing and spectrum-allocation policy directly in its weights using only a few simulation runs as feedback, with no retraining.

- **[AtlasEdit: From Adaptation Knowledge to Sparse Weight Updates](https://arxiv.org/abs/2612.00475)** [![arXiv](https://img.shields.io/badge/arXiv-2612.00475-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.00475)<br>
  <sub>*Dayong Ren and Piaopiao Yu* · 2026-11-30 · 0 citations</sub><br>
  An LLM reads a diagnostic "weight atlas" of a vision model and writes regional edit programs that numerical optimization turns into screened sparse weight patches, a hybrid of language planning and direct weight writing.

- **[Language-model agents map and edit the weights of climate emulators](https://arxiv.org/abs/2611.41428)** [![arXiv](https://img.shields.io/badge/arXiv-2611.41428-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.41428)<br>
  <sub>*Dmitrii Pantiukhin et al.* · 2026-11-30 · 1 citation</sub><br>
  Takes agent-driven weight editing to scientific emulators, where supervised LLM agents measure weight sensitivity in weather and climate models and write targeted edits that stop a NeuralGCM blow-up and cut temperature biases in DLESyM and Pangu-Weather.

- **[Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting](https://arxiv.org/abs/2611.38273)** [![arXiv](https://img.shields.io/badge/arXiv-2611.38273-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.38273)<br>
  <sub>*Jiajun Fan et al.* · 2026-11-27 · 1 citation</sub><br>
  A frontier LLM agent diagnoses why a looped transformer degrades past its trained depth and writes a small readable readout edit into its weights, letting the model keep improving with extra loops without any retraining.

- **[WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits](https://arxiv.org/abs/2611.36398)** [![arXiv](https://img.shields.io/badge/arXiv-2611.36398-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.36398)<br>
  <sub>*Xu Huang et al.* · 2026-11-26 · 2 citations</sub><br>
  Has an LLM agent keep a deployed recommender up to date by writing symbolic edit programs over its parameters, validated on later interactions and chained across streaming updates, instead of re-running fine-tuning.

- **[Few-Shot Adaptation of Vision-Language Models via Agentic Model Editing](https://arxiv.org/abs/2611.34036)** [![arXiv](https://img.shields.io/badge/arXiv-2611.34036-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34036)<br>
  <sub>*Yusheng Zhao et al.* · 2026-11-25 · 1 citation</sub><br>
  An LLM agent inspects CLIP's parameters and activations and writes a per-domain adaptation program, including encoder weight edits, that beats prompt and adapter tuning even without backpropagation.

- **[Kolpona: An Agentic Framework with Gradient-Free Neuron Programming for RTL Generation](https://arxiv.org/abs/2611.33973)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33973-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33973)<br>
  <sub>*Musa Tur Farazi et al.* · 2026-11-25 · 1 citation</sub><br>
  Writes a handful of single neurons in closed form into an open-weight code LLM to remove failure habits, kept only when held-out testbenches improve, and roughly doubles Verilog pass rates without training.

- **[Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent](https://arxiv.org/abs/2611.33426)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33426-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33426)<br>
  <sub>*Sergei Koltcov et al.* · 2026-11-24 · 3 citations</sub><br>
  Frames agent weight repair and neuron pruning as one sparse-edit problem and runs random-edit, prompt-only and non-LLM controls, finding that standard procedures recover much of the gain once told where the agent edited.

- **[Temporal Weight Surgery: Repairing Video Grounding with LLM Editors](https://arxiv.org/abs/2611.33339)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33339-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33339)<br>
  <sub>*Ali Asgarov and Chris Thomas* · 2026-11-24 · 2 citations</sub><br>
  Lets an LLM trace a video-language model's timestamp-formatting errors to a single MLP layer or separator token and patch them in the weights, with independent sessions converging on the same diagnosis and every gain beating size-matched random edits.

- **[Can a Frontier LLM Repair a Quantized Network by Tool-Free Weight-Space Programming?](https://arxiv.org/abs/2611.33031)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33031-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33031) [![Code](https://img.shields.io/github/stars/urbste/weight-space-programming-ptq?style=flat-square&logo=github&label=Code)](https://github.com/urbste/weight-space-programming-ptq)<br>
  <sub>*Steffen Urban* · 2026-11-24 · 2 citations</sub><br>
  Shows that an LLM reasoning over integer kernel weights as text, with no tools or data, can rebalance 4-bit rounding errors and recover most of the accuracy lost to naive quantization.

- **[Weight-Space Programming for Targeted Repair of Robot Foundation Models](https://arxiv.org/abs/2611.31715)** [![arXiv](https://img.shields.io/badge/arXiv-2611.31715-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.31715)<br>
  <sub>*Kyle Coelho and Eugen Solowjow* · 2026-11-24 · 5 citations</sub><br>
  Brings agent-driven weight edits to a large vision-language-action policy, repurposing a few near-silent action-expert neurons so they fire in a recurring stuck state and trigger a specified corrective motion.

- **[TowerBridge: Bridging the Dual-Encoder Modality Gap via Weight-Space Programming](https://arxiv.org/abs/2611.31233)** [![arXiv](https://img.shields.io/badge/arXiv-2611.31233-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.31233)<br>
  <sub>*Hani Alomari et al.* · 2026-11-23 · 0 citations</sub><br>
  An LLM agent inspects both CLIP towers and writes closed-form weight edits that fix hard-negative retrieval, and its recurring edit is then distilled into a reusable recipe.

- **[Weight Coding: Evolving Web-Scale Recommenders through Direct Weight Edits with LLM Agents](https://arxiv.org/abs/2611.29613)** [![arXiv](https://img.shields.io/badge/arXiv-2611.29613-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.29613)<br>
  <sub>*Junpeng Hou et al.* · 2026-11-22 · 3 citations</sub><br>
  Brings agent-driven weight editing to production-scale recommenders, where an LLM agent hypothesises and executes direct parameter edits that beat a post-training fine-tune.

- **[Writing Weights or Training Them? Spatial Reasoning through Weight-Space Programming and Low-Rank Adaptation](https://arxiv.org/abs/2611.27089)** [![arXiv](https://img.shields.io/badge/arXiv-2611.27089-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.27089)<br>
  <sub>*Yalin Yang et al.* · 2026-11-20 · 1 citation</sub><br>
  Compares an LLM-written weight patch with LoRA fine-tuning on spatial-reasoning tasks for a small LM.

- **[Weight-space programming and mechanistic interpretability for model editing in particle physics](https://arxiv.org/abs/2611.27079)** [![arXiv](https://img.shields.io/badge/arXiv-2611.27079-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.27079) [![Code](https://img.shields.io/github/stars/rbonnetguerrini/WSP-mech-interp-for-model-editing-in-particle-physics?style=flat-square&logo=github&label=Code)](https://github.com/rbonnetguerrini/WSP-mech-interp-for-model-editing-in-particle-physics)<br>
  <sub>*Raphaël Bonnet-Guerrini et al.* · 2026-11-20 · 3 citations</sub><br>
  Combines LLM weight-space programming with SAE-guided analysis to remove an infrared-safety violation from a particle-physics foundation model by direct weight edits.

- **[Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models](https://arxiv.org/abs/2611.26841)** [![arXiv](https://img.shields.io/badge/arXiv-2611.26841-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.26841) [![Code](https://img.shields.io/github/stars/y3nk0/weight-space-programming-study?style=flat-square&logo=github&label=Code)](https://github.com/y3nk0/weight-space-programming-study)<br>
  <sub>*Konstantinos Skianis and Aristidis Likas* · 2026-11-19 · 13 citations</sub><br>
  Frontier editors turn in-context examples into MLP weight edits so a weaker LM performs the task with an empty prompt, matching ICL and LoRA fine-tuning.

- **[Training Vision Models for LLM-Driven Weight-Space Programming](https://arxiv.org/abs/2611.26408)** [![arXiv](https://img.shields.io/badge/arXiv-2611.26408-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.26408)<br>
  <sub>*Timo Ropinski and Sebastian Kranz* · 2026-11-19 · 5 citations</sub><br>
  Benchmarks LLM weight editing of CNNs and ViTs at scale and proposes training networks to be easier for LLMs to edit.

- **[Keel: A Frontier Model Teaches a Vision-Language Model by Rewriting Its Weights](https://arxiv.org/abs/2611.25257)** [![arXiv](https://img.shields.io/badge/arXiv-2611.25257-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25257)<br>
  <sub>*Jiajun Fan et al.* · 2026-11-18 · 3 citations</sub><br>
  A frontier model diagnoses why a small VLM falls into reasoning loops and fixes it by rewriting the VLM's weights, given only the symptom.

- **[Can Weight-Space Programming Alter Learned Ethical Priorities?](https://arxiv.org/abs/2611.24330)** [![arXiv](https://img.shields.io/badge/arXiv-2611.24330-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.24330)<br>
  <sub>*Kai Yi Ji* · 2026-11-18 · 0 citations</sub><br>
  Edits the fitted choice weights of a concept-supervised text model to change how it trades off keeping a pledge against helping more people.

- **[In Situ Training of Optical Neural Networks by Coding Agents](https://arxiv.org/abs/2611.23875)** [![arXiv](https://img.shields.io/badge/arXiv-2611.23875-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.23875)<br>
  <sub>*Ilker Oguz et al.* · 2026-11-18 · 0 citations</sub><br>
  Extends weight-space programming to physical hardware: a coding agent tunes an optical neural network from camera measurements, without a calibrated digital twin or gradients.

- **[HypoLoop: Revising Weight-Editing Plans from Scientific Feedback](https://arxiv.org/abs/2611.23718)** [![arXiv](https://img.shields.io/badge/arXiv-2611.23718-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.23718) [![Code](https://img.shields.io/github/stars/limengran98/HypoLoop?style=flat-square&logo=github&label=Code)](https://github.com/limengran98/HypoLoop)<br>
  <sub>*Mengran Li et al.* · 2026-11-18 · 1 citation</sub><br>
  Lets LLM-guided policies choose which weights to edit in scientific predictors and revise that editing plan from experimental feedback, with solvers computing the patches.

- **[Weight Space Programming for Vision Language Model Repair](https://arxiv.org/abs/2611.23615)** [![arXiv](https://img.shields.io/badge/arXiv-2611.23615-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.23615)<br>
  <sub>*Avinash Goutham Aluguvelly* · 2026-11-17 · 11 citations</sub><br>
  Plants faults in VLM weights and checks each repair a coding agent makes, revealing which cues gradient-free weight repairs rely on.

- **[What Does Weight-Space Programming Add to Diffusion Editing? Program Construction versus Score-Guided Refinement](https://arxiv.org/abs/2611.22228)** [![arXiv](https://img.shields.io/badge/arXiv-2611.22228-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.22228)<br>
  <sub>*Zitian Gao et al.* · 2026-11-17 · 4 citations</sub><br>
  Compares LM-written weight-update programs for diffusion concept editing against published editors and finds a mostly negative result.

- **[Can AI Mature a Model's Geometry? Training-Free Weight Baking in LLMs](https://arxiv.org/abs/2611.21310)** [![arXiv](https://img.shields.io/badge/arXiv-2611.21310-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.21310) [![Code](https://img.shields.io/github/stars/amingolnari/weight-baking?style=flat-square&logo=github&label=Code)](https://github.com/amingolnari/weight-baking)<br>
  <sub>*Amin Golnari and Saeid Sanei* · 2026-11-16 · 0 citations</sub><br>
  An analyst model reads topological summaries of a frozen LM's layers and proposes a transformation that is written into its FFN weights in closed form.

- **[Weight-Space Programming Changes How an LLM Uses Python for Computational Biology](https://arxiv.org/abs/2611.20566)** [![arXiv](https://img.shields.io/badge/arXiv-2611.20566-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.20566)<br>
  <sub>*Makoto Sato* · 2026-11-16 · 0 citations</sub><br>
  A frontier LLM edits a small LM's weights and changes how it uses Python on computational-biology problems, nearly doubling strictly correct answers.

- **[Weights & Caches: LLMs Can Program Tabular Foundation Models](https://arxiv.org/abs/2611.20174)** [![arXiv](https://img.shields.io/badge/arXiv-2611.20174-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.20174)<br>
  <sub>*Shi Bin Hoo et al.* · 2026-11-15 · 2 citations</sub><br>
  Shows that LLMs can program statistical computations into a tabular foundation model's weights directly.

- **[Mixed Signals: Weight-Space Programming for EEG and ECG](https://arxiv.org/abs/2611.13758)** [![arXiv](https://img.shields.io/badge/arXiv-2611.13758-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.13758)<br>
  <sub>*Dara Varam et al.* · 2026-11-10</sub><br>
  Applies LLM weight reading and editing to EEG and ECG models, repairing planted faults by reasoning rather than gradient descent.

- **[Initial Controlled Studies of Weight Space Programming in Biological Foundation Models](https://arxiv.org/abs/2612.02470)** [![arXiv](https://img.shields.io/badge/arXiv-2612.02470-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.02470) [![Code](https://img.shields.io/github/stars/daanishaqureshi/weight-space-biology?style=flat-square&logo=github&label=Code)](https://github.com/daanishaqureshi/weight-space-biology)<br>
  <sub>*Daanish Qureshi et al.* · 2026-11-09 · 1 citation</sub><br>
  An LLM edits a few hundred weights of a Cell2Sentence transcriptomic model so it predicts cell types held out of fine-tuning, though a marker-gene list written by the same LLM still does better.

- **[Distilling Instructions into Weights: Closed-Form Edits Fix a Robot Policy's Misreading](https://arxiv.org/abs/2611.11894)** [![arXiv](https://img.shields.io/badge/arXiv-2611.11894-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.11894) [![Code](https://img.shields.io/github/stars/adeeb10abbas/weightsmith?style=flat-square&logo=github&label=Code)](https://github.com/adeeb10abbas/weightsmith)<br>
  <sub>*Ali-Adeeb Abbas and Esmaeil Seraj* · 2026-11-09 · 4 citations</sub><br>
  Diagnoses a robot policy's misbound instruction and copies the effect of a correct rewording into its MLP weights in closed form, with a comparison against blind Claude editors that shows a known-good input is what makes edits work.

- **[GradReason: LLMs as Meta-Learners that Replace Training Epochs with Training-Data-Free Weight Updates](https://arxiv.org/abs/2611.11005)** [![arXiv](https://img.shields.io/badge/arXiv-2611.11005-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.11005)<br>
  <sub>*Ali Mohammadi Ruzbahani et al.* · 2026-11-07 · 5 citations</sub><br>
  Lets an LLM agent read weight and gradient snapshots mid-training and submit programs that write new weights in place of data epochs, then shows the discovered update (snapshot averaging) works equally well as a fixed rule.

- **[Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382)** [![arXiv](https://img.shields.io/badge/arXiv-2611.09382-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.09382) [![Code](https://img.shields.io/github/stars/WSP-Scope/WSP-Scope-Project?style=flat-square&logo=github&label=Code)](https://github.com/WSP-Scope/WSP-Scope-Project)<br>
  <sub>*Junru Hu et al.* · 2026-11-06 · 40 citations</sub><br>
  Systematic study of agent weight-editing trajectories on small LMs: small localized edits can give large gains, but generalization across tasks is inconsistent.

- **[Can LLMs Debug Robots by Editing Their Weights?](https://arxiv.org/abs/2611.09376)** [![arXiv](https://img.shields.io/badge/arXiv-2611.09376-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.09376)<br>
  <sub>*Jusheng Zhang et al.* · 2026-11-06 · 23 citations</sub><br>
  An LLM repairs a robot foundation policy's instruction grounding by editing a few dozen embedding rows with simulator feedback and no gradient updates.

- **[WeightLoop: Weight-Space Programming with Experimental Feedback](https://arxiv.org/abs/2611.07319)** [![arXiv](https://img.shields.io/badge/arXiv-2611.07319-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.07319) [![Code](https://img.shields.io/github/stars/limengran98/WeightLoop?style=flat-square&logo=github&label=Code)](https://github.com/limengran98/WeightLoop)<br>
  <sub>*Mengran Li et al.* · 2026-11-05 · 19 citations</sub><br>
  Turns experimental feedback into persistent weight corrections of scientific predictors through LLM-written update programs.

- **[Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/)** [![Blog post (MIT CSAIL)](https://img.shields.io/badge/Blog_post_%28MIT_CSAIL%29-orange?style=flat-square)](https://rikiyat.github.io/blog/weight-space-programming/) [![Code](https://img.shields.io/github/stars/RikiyaT/lm_understand-logs?style=flat-square&logo=github&label=Code)](https://github.com/RikiyaT/lm_understand-logs)<br>
  <sub>*Rikiya Takehi et al.* · 2026-11-02</sub><br>
  The post that introduced weight-space programming, showing that a frontier LLM can read raw weights, repair networks such as a looping small reasoning model, and write small networks from scratch, all without gradients.

- **[Reinforcement Learning for Neural Model Editing](https://arxiv.org/abs/2606.13461)** [![Findings of EACL 2027](https://img.shields.io/badge/Findings_of_EACL_2027-blue?style=flat-square)](https://arxiv.org/abs/2606.13461)<br>
  <sub>*Shaivi Malik* · 2026-06-11 · 2 citations</sub><br>
  Frames weight editing as an RL environment in which a learned agent scales or shifts individual weights from reward feedback, an early non-LLM take on agent-driven weight edits.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="adding-capabilities-to-trained-models"></a>
### Adding Capabilities to Trained Models (6)

*An LLM or agent writes new modules, neurons, or circuits into an existing trained model to give it a capability it lacked, leaving its original behaviour intact.*

- **[QwenQPU: A Large Language Model with an Internal Quantum Processing Unit](https://arxiv.org/abs/2612.44012)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44012-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44012) [![Code](https://img.shields.io/github/stars/xi-zhao/QwenQPU?style=flat-square&logo=github&label=Code)](https://github.com/xi-zhao/QwenQPU)<br>
  <sub>*Xi Zhao et al.* · 2026-12-27 · 0 citations</sub><br>
  Compiles a small quantum circuit simulator into four standard Qwen layers, with every stored amplitude at a known location that can be verified or altered.

- **[NeuroCRISPR: A Weight-Space Programming System via Generalized Schur-Complement Absorption](https://arxiv.org/abs/2612.29914)** [![arXiv](https://img.shields.io/badge/arXiv-2612.29914-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.29914)<br>
  <sub>*Ziyang Huang et al.* · 2026-12-18 · 1 citation</sub><br>
  Treats redundancy as writable space: a Schur-complement update frees neurons by shifting their contribution onto others, and the freed slots can then be programmed with new context-dependent behaviour.

- **[NeuralOS: Exact Removal of Weight Programs by Deterministic Replay](https://arxiv.org/abs/2612.11933)** [![arXiv](https://img.shields.io/badge/arXiv-2612.11933-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.11933)<br>
  <sub>*Adeyinka P. Adedigba et al.* · 2026-12-07 · 0 citations</sub><br>
  Treats a network that hosts several installed weight programs like an operating system, logging every update so one program can be removed exactly by replay rather than by subtracting its stale edit.

- **[Weight-Space Micromachines: Brain Implants for LLMs](https://papail.io/papers/wsm/)** [![Blog post (papail.io)](https://img.shields.io/badge/Blog_post_%28papail.io%29-orange?style=flat-square)](https://papail.io/papers/wsm/) [![Code](https://img.shields.io/github/stars/anadim/weight-space-micromachines?style=flat-square&logo=github&label=Code)](https://github.com/anadim/weight-space-micromachines)<br>
  <sub>*Dimitris Papailiopoulos* · 2026-11-25</sub><br>
  A coding agent writes small exact modules (a calculator, a mistake detector, image inputs, memory) into weight space and attaches them to a frozen LLM, where they stay off until needed and lift benchmarks, alone or combined with RL.

- **[Don't Train It, Write It: An AI Agent Writes New Capabilities into Language Model Weights](https://arxiv.org/abs/2611.28483)** [![arXiv](https://img.shields.io/badge/arXiv-2611.28483-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.28483)<br>
  <sub>*Santiago Rivadeneira Quintero* · 2026-11-21 · 3 citations</sub><br>
  An agent installs new capabilities, including exact long multiplication, by adding hand-written gated heads and neurons to a pretrained LLM while leaving its other outputs exactly unchanged.

- **[WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476)** [![arXiv](https://img.shields.io/badge/arXiv-2611.25476-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25476) [![Code](https://img.shields.io/github/stars/Gen-Verse/WeightCode?style=flat-square&logo=github&label=Code)](https://github.com/Gen-Verse/WeightCode)<br>
  <sub>*Bo Li et al.* · 2026-11-19 · 23 citations</sub><br>
  A frozen LM writes executable weight programs that install new capabilities into trained vision and navigation networks, outperforming fine-tuning baselines.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="writing-weights-from-scratch"></a>
### Writing Weights from Scratch (28)

*An LLM writes every weight of a new network from a specification, with no training.*

- **[Neural Space Programming: Compiling Natural Language into Biological Neural System](https://arxiv.org/abs/2612.50985)** [![arXiv](https://img.shields.io/badge/arXiv-2612.50985-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.50985) [![Code](https://img.shields.io/github/stars/yuxiangwei0808/Neural-Space-Programming?style=flat-square&logo=github&label=Code)](https://github.com/yuxiangwei0808/Neural-Space-Programming)<br>
  <sub>*Yuxiang Wei et al.* · 2026-12-31</sub><br>
  Moves weight writing from feed-forward nets to simulated biological circuits that run in closed loop, and shows the written wiring stays readable enough for another LLM to find, edit or transplant the part behind a behaviour.

- **[V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming](https://arxiv.org/abs/2612.46069)** [![arXiv](https://img.shields.io/badge/arXiv-2612.46069-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.46069)<br>
  <sub>*Haochen Liu et al.* · 2026-12-29 · 0 citations</sub><br>
  Gives model-written robot controllers sight by feeding them geometry from frozen vision models, then revises the written weights between physical rollouts until a real arm can insert a power plug.

- **[Can Large Language Models Directly Construct Neural Robot Policies?](https://arxiv.org/abs/2612.45610)** [![arXiv](https://img.shields.io/badge/arXiv-2612.45610-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.45610)<br>
  <sub>*Qian Ye et al.* · 2026-12-28 · 0 citations</sub><br>
  Has LLMs author single multi-task manipulation policies, both conventional and spiking, that exceed 90% success over all 40 LIBERO tasks without gradient-based policy training (LAW).

- **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41432-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41432) [![Code](https://img.shields.io/github/stars/mbzuai-oryx/LoopedWSP?style=flat-square&logo=github&label=Code)](https://github.com/mbzuai-oryx/LoopedWSP)<br>
  <sub>*Abdelrahman Elsayed et al.* · 2026-12-24 · 3 citations</sub><br>
  An LLM hand-writes every weight of a small looped transformer that repeats one block as long as needed, solving all of the hard mazes it fails to solve itself and scaling to far longer algorithmic tasks.

- **[WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333)** [![arXiv](https://img.shields.io/badge/arXiv-2612.29333-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.29333)<br>
  <sub>*Ziqian Wang et al.* · 2026-12-17 · 1 citation</sub><br>
  A VLM writes and then revises a small tactile control network for a dexterous hand between rollouts, reaching near-PPO success in simulation with at most 32 rollouts and working policies on real hardware in a handful of trials.

- **[Weight-Space Programming of Reusable Neural Representations for Human Activity Recognition](https://arxiv.org/abs/2612.28354)** [![arXiv](https://img.shields.io/badge/arXiv-2612.28354-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.28354)<br>
  <sub>*Civitarese Gabriele* · 2026-12-17 · 1 citation</sub><br>
  Uses an LLM to program sensor encoders from movement domain knowledge and shows, with weight-permutation controls, that these written weights serve as reusable features and initializations that beat random init and sometimes self-supervised pretraining.

- **[Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights](https://arxiv.org/abs/2612.26840)** [![arXiv](https://img.shields.io/badge/arXiv-2612.26840-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.26840)<br>
  <sub>*Yue Lin et al.* · 2026-12-16 · 0 citations</sub><br>
  Agents in multi-agent games commit to LLM-written ReLU policy networks that opponents inspect before play, and the paper shows that raw-weight LLM readers can be fooled by equivalent encodings while an exact MILP verifier cannot.

- **[From Code to Weights: LLM-Assisted Synthesis of Programmable Neural Circuits for Cloud Resource Management](https://arxiv.org/abs/2612.25465)** [![arXiv](https://img.shields.io/badge/arXiv-2612.25465-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.25465)<br>
  <sub>*Moysis Symeonides* · 2026-12-15 · 0 citations</sub><br>
  Has LLM agents write exact workload-placement algorithms as fixed-weight circuits, and finds that settling the architecture before the coefficients makes construction far more reliable.

- **[Initializing Kolmogorov-Arnold Networks by Weight-Space Programming](https://arxiv.org/abs/2612.23884)** [![arXiv](https://img.shields.io/badge/arXiv-2612.23884-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.23884)<br>
  <sub>*Tomoyasu Shimada et al.* · 2026-12-15 · 0 citations</sub><br>
  Uses LLM-written weights as a starting point rather than a finished model, showing that a KAN whose every weight an LLM wrote from 40 samples trains more reliably than random or scale-tuned starts.

- **[LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback](https://arxiv.org/abs/2612.22787)** [![arXiv](https://img.shields.io/badge/arXiv-2612.22787-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22787) [![Code](https://img.shields.io/github/stars/dishierweidu/llm-inference-as-a-learning-rule?style=flat-square&logo=github&label=Code)](https://github.com/dishierweidu/llm-inference-as-a-learning-rule)<br>
  <sub>*Zihe Zhao and Yutao Yue* · 2026-12-14 · 0 citations</sub><br>
  Puts an LLM in the optimizer's seat, rewriting a small network's full weight vector from loss values alone over 1,400 steps, and audits whether its moves actually respond to the feedback.

- **[AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming](https://arxiv.org/abs/2612.21586)** [![arXiv](https://img.shields.io/badge/arXiv-2612.21586-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.21586)<br>
  <sub>*Ningning Jiang et al.* · 2026-12-14 · 0 citations</sub><br>
  Has an LLM first write a shared multi-task control policy from task specs and then repair it edit by edit, keeping an edit only if the cross-task mean improves, to grow capabilities without gradients or forgetting.

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537)** [![arXiv](https://img.shields.io/badge/arXiv-2612.10537-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.10537)<br>
  <sub>*Yucheng Yuan et al.* · 2026-12-07 · 6 citations</sub><br>
  A 74-task biomedical suite where agents write every weight of a predictor from a task card alone, showing that domain knowledge can be compiled into inspectable networks that rival few-shot trained models.

- **[Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs](https://arxiv.org/abs/2612.01168)** [![arXiv](https://img.shields.io/badge/arXiv-2612.01168-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.01168)<br>
  <sub>*Janis Zenkner et al.* · 2026-12-01 · 2 citations</sub><br>
  Has an LLM agent set every weight of a small sparse ReLU network from tabular training data with fitting forbidden, and the hand-engineered networks beat the same architecture trained by gradient descent on most of 30 TabArena tasks.

- **[Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game](https://arxiv.org/abs/2611.36330)** [![arXiv](https://img.shields.io/badge/arXiv-2611.36330-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.36330)<br>
  <sub>*Yu-Chen Hsu and Li-Hsing Yen* · 2026-11-26 · 1 citation</sub><br>
  Has an LLM write every weight of a UAV policy network in a multi-agent game and accepts each written weight set only when it raises that UAV's own score, a game-theoretic acceptance rule for LLM-authored policies.

- **[Spec2Weights: Certifying Networks that a Language Model Writes from a Specification](https://arxiv.org/abs/2611.34711)** [![arXiv](https://img.shields.io/badge/arXiv-2611.34711-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34711)<br>
  <sub>*Soumik Bhattacharjee et al.* · 2026-11-25 · 1 citation</sub><br>
  Pairs LLM-written MLP, CNN, RNN and GNN weights with float32-exact proofs (enumeration, SMT, induction), turning hand-written networks into certified programs and pinpointing where each one stops being exact.

- **[Weight-Space Programming Doesn't Need Transformers](https://arxiv.org/abs/2611.22055)** [![arXiv](https://img.shields.io/badge/arXiv-2611.22055-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.22055) [![Code](https://img.shields.io/github/stars/effl-lab/Weight-Space-Programming?style=flat-square&logo=github&label=Code)](https://github.com/effl-lab/Weight-Space-Programming)<br>
  <sub>*Hyunjong Ok and Jaeho Lee* · 2026-11-17 · 13 citations</sub><br>
  Lets LLMs that write weights by hand also choose the architecture, and finds they need not keep the transformer.

- **[Weight-Space Programming for Materials Science](https://arxiv.org/abs/2611.22013)** [![arXiv](https://img.shields.io/badge/arXiv-2611.22013-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.22013) [![Code](https://img.shields.io/github/stars/sheikhahnaf/weightspace-programming-for-material-science?style=flat-square&logo=github&label=Code)](https://github.com/sheikhahnaf/weightspace-programming-for-material-science)<br>
  <sub>*Sk Md Ahnaf Akif Alvi and Raymundo Arróyave* · 2026-11-17 · 1 citation</sub><br>
  An LLM writes the weights of a small candidate-ranking network from a task description, for materials discovery with almost no labels.

- **[Weight-space programming for tractor guidance controller: large language models natively write neural network weights that steer a real tractor](https://arxiv.org/abs/2611.21958)** [![arXiv](https://img.shields.io/badge/arXiv-2611.21958-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.21958)<br>
  <sub>*Timo Oksanen* · 2026-11-16 · 8 citations</sub><br>
  LLMs write and adapt the weights of a 253-parameter steering network that is deployed on a real tractor, with no optimizer.

- **[Zero-Shot Weight-Space Programming for Prediction and Classification of Target Variables in Structured Datasets](https://arxiv.org/abs/2611.19292)** [![arXiv](https://img.shields.io/badge/arXiv-2611.19292-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.19292)<br>
  <sub>*Eduardo C. Garrido-Merchán* · 2026-11-14 · 5 citations</sub><br>
  Has an LLM write every weight of a feed-forward network from a small dataset shown in full, so the LLM must do the statistical inference itself.

- **[Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)** [![arXiv](https://img.shields.io/badge/arXiv-2611.18114-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.18114) [![Code](https://img.shields.io/github/stars/csinva/weight-space-programming-autoresearch?style=flat-square&logo=github&label=Code)](https://github.com/csinva/weight-space-programming-autoresearch)<br>
  <sub>*Yash Mehta et al.* · 2026-11-13 · 15 citations</sub><br>
  An LLM agent programs the weights of transparent transformers and brain-encoding models so their computations stay human-readable.

- **[Compiling Known Rules into Compact Neural Agents: Weight-Space Programming on Unseen Games](https://arxiv.org/abs/2611.16981)** [![arXiv](https://img.shields.io/badge/arXiv-2611.16981-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.16981) [![Code](https://img.shields.io/github/stars/JensLehmann/weight-space-programming-games?style=flat-square&logo=github&label=Code)](https://github.com/JensLehmann/weight-space-programming-games)<br>
  <sub>*Jens Lehmann* · 2026-11-12 · 11 citations</sub><br>
  LLM writers compile known game rules directly into the weights of compact recurrent agents that generalize to unseen levels.

- **[Weight-Space Programming for Medical Imaging: Do We Still Need Training Data?](https://arxiv.org/abs/2611.12066)** [![arXiv](https://img.shields.io/badge/arXiv-2611.12066-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.12066) [![Code](https://img.shields.io/github/stars/MaximilianLindholz/weight-space-programming-medical?style=flat-square&logo=github&label=Code)](https://github.com/MaximilianLindholz/weight-space-programming-medical)<br>
  <sub>*Maximilian Lindholz et al.* · 2026-11-09 · 14 citations</sub><br>
  Has LLMs write the weights of medical image classifiers from medical knowledge alone, asking whether training data is needed at all.

- **[Weight-Space Programming of Policies and Their Verification via Model Checking](https://arxiv.org/abs/2611.11604)** [![arXiv](https://img.shields.io/badge/arXiv-2611.11604-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.11604) [![Code](https://img.shields.io/github/stars/LAVA-LAB/COOL-MC?style=flat-square&logo=github&label=Code)](https://github.com/LAVA-LAB/COOL-MC)<br>
  <sub>*Dennis Gross* · 2026-11-08 · 11 citations</sub><br>
  Combines LLM-written policy weights with probabilistic model checking so that a written policy can be verified against a formal requirement.

- **[Weight-Space Programming of Variational Quantum Circuits: Large Language Models Write Quantum Circuit Parameters Without an Optimizer](https://arxiv.org/abs/2611.11537)** [![arXiv](https://img.shields.io/badge/arXiv-2611.11537-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.11537) [![Code](https://img.shields.io/github/stars/DebarshiKunduPSU/Quantum-Weight-Space-Programming?style=flat-square&logo=github&label=Code)](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming)<br>
  <sub>*Debarshi Kundu et al.* · 2026-11-08 · 5 citations</sub><br>
  Extends weight writing to quantum computing: an LLM sets variational quantum circuit angles directly, with no optimizer.

- **[Physics2Weight: Direct Neural Network Architecture and Weight Generation from Physical Laws Using Large Language Models](https://arxiv.org/abs/2611.12954)** [![arXiv](https://img.shields.io/badge/arXiv-2611.12954-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.12954)<br>
  <sub>*Shogo Sato et al.* · 2026-11-07 · 2 citations</sub><br>
  Has an LLM generate both the architecture and the weights of networks that solve PDEs directly from the governing physical laws (Physics2Weight).

- **[Can a Language Model Write the Weights? An Empirical Study of LLM-Written Scoring Networks for Column Generation and MILP Branching, with a Bus-Driver Scheduling Application](https://arxiv.org/abs/2611.09559)** [![arXiv](https://img.shields.io/badge/arXiv-2611.09559-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.09559) [![Code](https://img.shields.io/github/stars/butkeraites/llm-written-weights-or?style=flat-square&logo=github&label=Code)](https://github.com/butkeraites/llm-written-weights-or)<br>
  <sub>*Renan Butkeraites* · 2026-11-06 · 2 citations</sub><br>
  Has an LLM write small scoring networks for column generation and MILP branching in exact optimization solvers.

- **[Zero-Shot Weight-Space Programming Across a Difficulty-Graded Ladder of Two-Player Games](https://arxiv.org/abs/2611.09271)** [![arXiv](https://img.shields.io/badge/arXiv-2611.09271-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.09271)<br>
  <sub>*Eduardo C. Garrido-Merchán* · 2026-11-06 · 5 citations</sub><br>
  Tests how far zero-shot hand-writing of network weights goes across games of increasing difficulty, from Nim to a chess endgame.

- **[NeuronGen: Neural Network Parameter Generation via Large Language Models](https://arxiv.org/abs/2505.12470)** [![arXiv](https://img.shields.io/badge/arXiv-2505.12470-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.12470)<br>
  <sub>*Jiaqi Wang et al.* · 2025-05-18 · 4 citations</sub><br>
  Has an LLM directly emit the parameters of small networks from task, data, and architecture descriptions, an early instance of LLM-written weights.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="self-editing-models"></a>
### Self-Editing Models (10)

*Models that produce updates to their own weights.*

- **[Self-Editing of Small Open-Weight Language Models with Trial Forward Passes](https://arxiv.org/abs/2612.45929)** [![arXiv](https://img.shields.io/badge/arXiv-2612.45929-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.45929)<br>
  <sub>*Navapat Nananukul and Mayank Kejriwal* · 2026-12-29 · 0 citations</sub><br>
  Finds that 4B and 9B models become noticeably better at editing themselves when they can test a candidate weight program with real forward passes before committing to it.

- **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479)** [![arXiv](https://img.shields.io/badge/arXiv-2612.35479-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35479)<br>
  <sub>*Shenxi Wu et al.* · 2026-12-21 · 2 citations</sub><br>
  Turns weight editing on the editor: a 27B model that is good at repairing a solver's weights rewrites its own to breed a better editor, and the gains carry over to unseen tasks.

- **[CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering](https://arxiv.org/abs/2612.21750)** [![arXiv](https://img.shields.io/badge/arXiv-2612.21750-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.21750)<br>
  <sub>*Zhijian Wei et al.* · 2026-12-14 · 0 citations</sub><br>
  Runs recursive improvement rounds where a research agent proposes weight-space edits among other interventions and only verified improvements are merged into the weights, making open-ended self-improvement cumulative.

- **[Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117)** [![arXiv](https://img.shields.io/badge/arXiv-2611.31117-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.31117)<br>
  <sub>*Jiajun Fan et al.* · 2026-11-23 · 5 citations</sub><br>
  A 27B embodied agent reviews its own episode logs and rewrites one of its own weight tensors between tasks, keeping only self-edits that pass its own regression tests.

- **[Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement](https://arxiv.org/abs/2611.29513)** [![arXiv](https://img.shields.io/badge/arXiv-2611.29513-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.29513)<br>
  <sub>*Linghua Zhang and Yunhe Li* · 2026-11-22 · 4 citations</sub><br>
  A model writes programs that build low-rank edits to its own weights from white-box primitives, and the edited model writes the next edit, improving over several generations without gradients.

- **[Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833)** [![arXiv](https://img.shields.io/badge/arXiv-2611.28833-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.28833)<br>
  <sub>*Guoming Ling et al.* · 2026-11-21 · 2 citations</sub><br>
  Has a small LLM read and edit its own weights and finds large math gains, but also that random-search editing often matches it, questioning whether the model understands its edits.

- **[BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization](https://arxiv.org/abs/2611.24578)** [![arXiv](https://img.shields.io/badge/arXiv-2611.24578-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.24578) [![Code](https://img.shields.io/github/stars/beita6969/BaseRSI?style=flat-square&logo=github&label=Code)](https://github.com/beita6969/BaseRSI)<br>
  <sub>*Mingda Zhang et al.* · 2026-11-18 · 1 citation</sub><br>
  A vision-language model internalizes the gains of its own prompt-and-tool harness by writing training-free, block-wise edits into its own weights, round after round.

- **[Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885)** [![arXiv](https://img.shields.io/badge/arXiv-2611.21885-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.21885)<br>
  <sub>*Jiajun Fan et al.* · 2026-11-16 · 17 citations</sub><br>
  A language model improves itself by reasoning about and rewriting its own weights, with no gradients or training run.

- **[Search over Self-Edit Strategies for LLM Adaptation](https://arxiv.org/abs/2601.14532)** [![arXiv](https://img.shields.io/badge/arXiv-2601.14532-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.14532) [![Code](https://img.shields.io/github/stars/cheongalc/search-self-edit-strategies?style=flat-square&logo=github&label=Code)](https://github.com/cheongalc/search-self-edit-strategies)<br>
  <sub>*Alistair Cheong et al.* · 2026-01-20 · 3 citations</sub><br>
  Lets an LLM choose its own self-edit strategy and hyperparameters, deciding from task feedback how its weights should be updated.

- **[Self-Adapting Language Models](https://arxiv.org/abs/2506.10943)** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.10943) [![Code](https://img.shields.io/badge/Code-available-success?style=flat-square)](https://github.com/Continual-Intelligence)<br>
  <sub>*Adam Zweiger et al.* · 2025-06-12 · 144 citations</sub><br>
  An LLM generates its own self-edits (fine-tuning data and update directives) that become persistent weight updates, trained with RL (SEAL).

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="replications-critiques-and-alternatives"></a>
### Replications, Critiques and Alternatives (36)

*Independent replications, tests of what the reading and writing really rely on, and non-LLM alternatives to the same edits.*

- **[A Systematic Study into Weight-Space Programming](https://arxiv.org/abs/2612.48142)** [![arXiv](https://img.shields.io/badge/arXiv-2612.48142-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.48142) [![Code](https://img.shields.io/github/stars/Jiawen-Dai/Weight-Space-Study?style=flat-square&logo=github&label=Code)](https://github.com/Jiawen-Dai/Weight-Space-Study)<br>
  <sub>*Jiawen Dai and Yue Song* · 2026-12-30 · 0 citations</sub><br>
  Varies an LLM's access to tools, examples and feedback, and finds it can read a CNN's classes from weights alone, while its best written programs lean on fitting to data and still trail backpropagation.

- **[Weight-Space Programming as Compilation](https://arxiv.org/abs/2612.46094)** [![arXiv](https://img.shields.io/badge/arXiv-2612.46094-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.46094) [![Code](https://img.shields.io/github/stars/ahmedehabb/wsp-compiler?style=flat-square&logo=github&label=Code)](https://github.com/ahmedehabb/wsp-compiler)<br>
  <sub>*Ahmed Bahloul* · 2026-12-29 · 0 citations</sub><br>
  Replaces the LLM's hand-written floats with a deterministic compiler from Python logic to weights, which beats frontier LLM baselines on eight WeightBench tasks and allows formal checks and decompilation.

- **[Writing Features, Struggling to Classify: Inside Zero-Shot Weight-Space Programming](https://arxiv.org/abs/2612.41919)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41919-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41919)<br>
  <sub>*Yoshihiro Yamada* · 2026-12-25 · 0 citations</sub><br>
  Locates the weak point of classifiers an LLM writes from scratch: early filters in narrow networks are useful, but the final layer is poorly calibrated and rewriting it does not help.

- **[Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214)** [![arXiv](https://img.shields.io/badge/arXiv-2612.36214-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.36214) [![Code](https://img.shields.io/github/stars/aip-hd-research/wsp_for_ke?style=flat-square&logo=github&label=Code)](https://github.com/aip-hd-research/wsp_for_ke)<br>
  <sub>*Nikolai Bolik and Artur Andrzejak* · 2026-12-22 · 1 citation</sub><br>
  Finds that agents asked to edit facts mostly reuse known editing recipes from memory instead of reasoning from the weights they read, then distils their few original ideas into an editor with fewer side effects than ROME.

- **[Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment](https://arxiv.org/abs/2612.35333)** [![arXiv](https://img.shields.io/badge/arXiv-2612.35333-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35333)<br>
  <sub>*Christoph Metzl et al.* · 2026-12-21 · 0 citations</sub><br>
  Test under a protocol fixed in advance where agents' edits to a lightning-forecast network beat the unchanged model but not a two-parameter recalibration on a new season, a case for stronger baselines in weight-editing claims.

- **[Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187)** [![arXiv](https://img.shields.io/badge/arXiv-2612.35187-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35187) [![Code](https://img.shields.io/github/stars/johnhalloran321/sand-steer?style=flat-square&logo=github&label=Code)](https://github.com/johnhalloran321/sand-steer)<br>
  <sub>*John T. Halloran* · 2026-12-21 · 1 citation</sub><br>
  Negative result for weight editing: none of 42 steering and weight-edit configurations gives a model's non-thinking mode the accuracy of its reasoning mode, so the author uses a nudge only to decide when to reason.

- **[Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs](https://arxiv.org/abs/2612.29121)** [![arXiv](https://img.shields.io/badge/arXiv-2612.29121-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.29121)<br>
  <sub>*Lorenzo Calisti et al.* · 2026-12-17 · 0 citations</sub><br>
  Has Claude models fill in every weight of a zero-initialized 1D CNN for wearable activity recognition and finds that supervised training on a tenth of the data still wins while WSP costs orders of magnitude more energy.

- **[Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474)** [![arXiv](https://img.shields.io/badge/arXiv-2612.27474-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.27474)<br>
  <sub>*Martin Krüger et al.* · 2026-12-16 · 0 citations</sub><br>
  Benchmarks 14 open-weight LLMs on reading, repairing and writing networks and finds that none is strong across the board, with tool offloading and reasoning-tuned long computation driving most of the success.

- **[Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data](https://arxiv.org/abs/2612.26234)** [![arXiv](https://img.shields.io/badge/arXiv-2612.26234-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.26234) [![Code](https://img.shields.io/github/stars/lusob/wsp-automl?style=flat-square&logo=github&label=Code)](https://github.com/lusob/wsp-automl)<br>
  <sub>*Luis Sobrecueva Menendez* · 2026-12-16 · 1 citation</sub><br>
  Rules out dataset memorisation by testing LLM-written tabular networks on data recorded after the model's cutoff, finding that feature names still help but that simpler LLM-to-model pipelines do just as well.

- **[Can Weight-Space Programming Replace GRPO for LLM Post-Training?](https://arxiv.org/abs/2612.25872)** [![arXiv](https://img.shields.io/badge/arXiv-2612.25872-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.25872)<br>
  <sub>*Kuiye Ding et al.* · 2026-12-16 · 3 citations</sub><br>
  A matched comparison with GRPO traces most agent-made reasoning gains to rescaling one or two end-of-turn or answer-tag embeddings, a format repair that constrained decoding matches without touching weights.

- **[Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing](https://arxiv.org/abs/2612.19633)** [![arXiv](https://img.shields.io/badge/arXiv-2612.19633-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.19633) [![Code](https://img.shields.io/github/stars/skethz/beyond-loop-escape?style=flat-square&logo=github&label=Code)](https://github.com/skethz/beyond-loop-escape)<br>
  <sub>*Seungki Hong and Taekwang Jang* · 2026-12-12 · 1 citation</sub><br>
  Pre-registered controls separate agent edits that merely hijack a repetition-detecting neuron from ones that truncate recurrent head horizons, showing benchmark gains from loop-fixing edits can mislead about mechanism and transfer.

- **[Beyond Source Code: Can Language Models Program Raw Representations?](https://arxiv.org/abs/2612.10079)** [![arXiv](https://img.shields.io/badge/arXiv-2612.10079-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.10079)<br>
  <sub>*Haiwen Yi and Xinyuan Song* · 2026-12-06 · 1 citation</sub><br>
  Places weight writing alongside bytecode, executables and encodings in a benchmark with freshly randomized formats, separating whether models follow stated rules from whether they can build exactly correct artifacts.

- **[RV-WSP: Forward-Only Weight Editing for Ten-Class Visual Recognition](https://arxiv.org/abs/2612.07010)** [![arXiv](https://img.shields.io/badge/arXiv-2612.07010-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.07010)<br>
  <sub>*Haonan Tong and Zheng Pan* · 2026-12-04 · 1 citation</sub><br>
  A no-LLM baseline for VLM weight-space programming that rewrites only the ten class-answer vocabulary rows by ridge regression on cached activations, landing close to rank-8 LoRA at a fraction of the storage.

- **[Can an LLM Write a Medical Classifier's Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays](https://arxiv.org/abs/2612.08165)** [![arXiv](https://img.shields.io/badge/arXiv-2612.08165-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.08165) [![Code](https://img.shields.io/github/stars/mahdhindi/llm-written-cxr-weights?style=flat-square&logo=github&label=Code)](https://github.com/mahdhindi/llm-written-cxr-weights)<br>
  <sub>*Mahd Hindi et al.* · 2026-12-03 · 1 citation</sub><br>
  Puts LLM weight-writing on real medical images against fair baselines and finds that its gain comes from picking edge texture as the cue, which a fixed no-LLM filter bank matches or beats.

- **[How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B](https://arxiv.org/abs/2612.05890)** [![arXiv](https://img.shields.io/badge/arXiv-2612.05890-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.05890) [![Code](https://img.shields.io/badge/Code-available-success?style=flat-square)](https://osf.io/3r9vq)<br>
  <sub>*Theodore O. Cochran* · 2026-12-03 · 1 citation</sub><br>
  Preregistered re-test of the headline Qwen3.5-0.8B MATH-500 weight edit, finding that simply switching thinking off recovers most of the gap, so the edit's benefit is confined to the thinking-mode configuration.

- **[Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model](https://arxiv.org/abs/2611.39858)** [![arXiv](https://img.shields.io/badge/arXiv-2611.39858-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.39858) [![Code](https://img.shields.io/github/stars/misraj-ai/wsp-vlm?style=flat-square&logo=github&label=Code)](https://github.com/misraj-ai/wsp-vlm)<br>
  <sub>*Khalil Hennara et al.* · 2026-11-29 · 1 citation</sub><br>
  Runs a WSP agent on a vision-language model for OCR and visual math and finds that its readout and rank-1 edits reshape how the model writes but cannot supply a missing skill, and that the agent overfits whatever proxy it is scored on.

- **[Can AI Agents Repair Patient World Models?](https://arxiv.org/abs/2612.13763)** [![arXiv](https://img.shields.io/badge/arXiv-2612.13763-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.13763) [![Code](https://img.shields.io/github/stars/Yangxinyee/patient-wm-agent-repair?style=flat-square&logo=github&label=Code)](https://github.com/Yangxinyee/patient-wm-agent-repair)<br>
  <sub>*Xinye Yang et al.* · 2026-11-27 · 1 citation</sub><br>
  Scores agent weight edits to clinical simulators against known ground-truth drug effects and shows that edits passing the agent's own checks often remain wrong on doses and outputs nobody asked about.

- **[Generalization, Explainability and Limitation of Weight-Space Programming](https://arxiv.org/abs/2611.37841)** [![arXiv](https://img.shields.io/badge/arXiv-2611.37841-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.37841) [![Code](https://img.shields.io/github/stars/StanfordBioinformatics/WEBench?style=flat-square&logo=github&label=Code)](https://github.com/StanfordBioinformatics/WEBench)<br>
  <sub>*Ali Sharifi-Zarchi and Amir Bahmani* · 2026-11-27 · 5 citations</sub><br>
  Probes whether weight-space programming is more than familiarity with common architectures by varying one factor at a time across 210 small-network tasks, finding that most successes rest on human-checkable techniques and mapping where they stop working.

- **[Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?](https://arxiv.org/abs/2611.38097)** [![arXiv](https://img.shields.io/badge/arXiv-2611.38097-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.38097) [![Code](https://img.shields.io/github/stars/Yangxinyee/steering-out-of-the-loop?style=flat-square&logo=github&label=Code)](https://github.com/Yangxinyee/steering-out-of-the-loop)<br>
  <sub>*Xinye Yang et al.* · 2026-11-26 · 9 citations</sub><br>
  Audits the headline MATH-500 weight edit with a beyond-reach test against decoding-only fixes and concludes that it mostly releases ability the model already had, since turning off thinking recovers most of the gain.

- **[Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries](https://arxiv.org/abs/2611.34612)** [![arXiv](https://img.shields.io/badge/arXiv-2611.34612-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34612)<br>
  <sub>*Lin Yao* · 2026-11-25 · 11 citations</sub><br>
  Argues that many LLM-driven weight edits can be reproduced by a deterministic probe-localize-edit-verify pipeline with no LLM in the loop, and maps where such forward-only edits stop working.

- **[A Bias in Disguise: Tiny Gradient Edits Stop a Small Language Model's Thinking Loops and Complement a Frontier Model's Weight Edit](https://arxiv.org/abs/2611.33133)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33133-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33133)<br>
  <sub>*Hussamuddin Syed* · 2026-11-24 · 1 citation</sub><br>
  Supplies the gradient baseline for the headline LLM-written MATH-500 edit, shows the effect reduces to a few constant residual-stream vectors, and finds the two edits stack.

- **[Reparameterizing Your Object Detectors for Weight Space Programming](https://arxiv.org/abs/2611.29882)** [![arXiv](https://img.shields.io/badge/arXiv-2611.29882-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.29882) [![Code](https://img.shields.io/github/stars/WongKinYiu/ODWSP?style=flat-square&logo=github&label=Code)](https://github.com/WongKinYiu/ODWSP)<br>
  <sub>*Chien-Yao Wang* · 2026-11-23 · 1 citation</sub><br>
  A non-LLM route to backprop-free detector editing that lifts layers into function-preserving subspaces where direct weight updates stop stalling, then folds them back.

- **[When Can a Rewiring Control Test LLM Weight Readers? C2 and an Eligibility Protocol](https://arxiv.org/abs/2611.29120)** [![arXiv](https://img.shields.io/badge/arXiv-2611.29120-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.29120)<br>
  <sub>*Vaishak Girish Kumar and Sanika Vilas Najan* · 2026-11-22 · 0 citations</sub><br>
  Proposes a readout-permutation counterfactual and an eligibility protocol for telling whether an LLM weight reader computes the network or merely recognizes weight fingerprints.

- **[Where Does Weight-Space Programming Help in Repairing Vision Models?](https://arxiv.org/abs/2611.28781)** [![arXiv](https://img.shields.io/badge/arXiv-2611.28781-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.28781)<br>
  <sub>*Zhuangzi Li et al.* · 2026-11-21 · 5 citations</sub><br>
  Tests a weight-editing agent on vision models with known deployment faults and finds a post-hoc script matches it on familiar faults while the agent wins on unfamiliar ones.

- **[A CPU Inside an LLM: Zero-Gradient Compilation of Exact Circuits into Pretrained Weights](https://arxiv.org/abs/2611.26450)** [![arXiv](https://img.shields.io/badge/arXiv-2611.26450-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.26450)<br>
  <sub>*Tanmay Sah* · 2026-11-19 · 4 citations</sub><br>
  A closed-form compiler, with no LLM in the loop, that grafts exact arithmetic and Boolean circuits into pretrained LM weights, a hand-derived counterpart to agent-written capabilities.

- **[Can an LLM Repair a Language Model in Weight Space Without Gradient Training?](https://arxiv.org/abs/2611.25613)** [![arXiv](https://img.shields.io/badge/arXiv-2611.25613-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25613)<br>
  <sub>*Bharath Kumar Bolla et al.* · 2026-11-19 · 2 citations</sub><br>
  A controlled study of LLM-guided transformer repair that compares the editor's choices against fixed projections, black-box search and LoRA to show when interactive selection actually matters.

- **[Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers](https://arxiv.org/abs/2611.21449)** [![arXiv](https://img.shields.io/badge/arXiv-2611.21449-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.21449)<br>
  <sub>*Roksana Goworek et al.* · 2026-11-16 · 24 citations</sub><br>
  Independent replication of LLM weight-space programming; finds that written networks behave like compiled programs and that weight reading relies mostly on the input layer.

- **[Just sort it! A note on the LP behind rank-one anti-loop edits](https://arxiv.org/abs/2611.21432)** [![arXiv](https://img.shields.io/badge/arXiv-2611.21432-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.21432) [![Code](https://img.shields.io/badge/Code-available-success?style=flat-square)](https://doi.org/10.5281/zenodo.24286137)<br>
  <sub>*Matteo Fischetti* · 2026-11-16 · 2 citations</sub><br>
  Shows that the sparse linear program behind the agent's rank-one anti-loop edit can be replaced by a simple sort, simplifying a celebrated WSP fix.

- **[Same Fix, Different Weights: Replicating Weight-Space Programming with Claude](https://arxiv.org/abs/2611.20953)** [![arXiv](https://img.shields.io/badge/arXiv-2611.20953-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.20953) [![Code](https://img.shields.io/github/stars/Cenrax/weight-space-programming-claude?style=flat-square&logo=github&label=Code)](https://github.com/Cenrax/weight-space-programming-claude)<br>
  <sub>*Subham Kundu* · 2026-11-16 · 10 citations</sub><br>
  Pre-registered replication of weight reading, repair, and writing with a different frontier model, with untrained-network and permutation controls.

- **[Weight-Space Audit of MIT-p50c and DNA Weight Editing (SGNE-CC) on Qwen3.5-0.8B at a 32,768-Token Generation Limit (EN / RU)](https://doi.org/10.5281/zenodo.24235218)** [![Technical report (Zenodo)](https://img.shields.io/badge/Technical_report_%28Zenodo%29-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24235218) [![Code](https://img.shields.io/github/stars/Nondual-Observer/dna-weight-editing?style=flat-square&logo=github&label=Code)](https://github.com/Nondual-Observer/dna-weight-editing)<br>
  <sub>*Igor M. Zhuk* · 2026-11-15</sub><br>
  Shows that full-budget greedy decoding without sampling penalties exposes hidden collapse in the MIT-p50c Qwen3.5-0.8B patch, and replaces it with a norm-preserving column rotation that holds accuracy.

- **[Can Large Language Models Optimize Pretrained Neural Network Weights? A Multi-Phase Empirical Evaluation of Gradient-Free Editing in YOLO26 Object Detection](https://arxiv.org/abs/2611.17789)** [![arXiv](https://img.shields.io/badge/arXiv-2611.17789-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.17789)<br>
  <sub>*Mohamed Abdallah Salem* · 2026-11-13 · 2 citations</sub><br>
  A negative result: on YOLO detectors, LLM-proposed weight edits show no significant advantage over a matched random-policy control or classical gradient-free optimizers.

- **[Tree-Ising: Repairing Language Models with Bit-Level Ising Edits](https://arxiv.org/abs/2611.14210)** [![arXiv](https://img.shields.io/badge/arXiv-2611.14210-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.14210) [![Code](https://img.shields.io/github/stars/TheQuantumGOAT/Tree-Ising?style=flat-square&logo=github&label=Code)](https://github.com/TheQuantumGOAT/Tree-Ising)<br>
  <sub>*Hadi Salloum and Ammar Ali* · 2026-11-10 · 3 citations</sub><br>
  Replaces an LLM agent's weight repair with a sparse discrete optimization over the model's own bits, a solver-based contrast to agent-driven editing.

- **[Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do When They Read and Edit Neural Network Weights](https://arxiv.org/abs/2612.07194)** [![arXiv](https://img.shields.io/badge/arXiv-2612.07194-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.07194)<br>
  <sub>*Laven Srivastava and Harsh Nandwani* · 2026-11-05 · 2 citations</sub><br>
  Uses counterfactual networks that keep familiar input layers but change behaviour to show frontier LLM weight readers confidently misidentify them, and maps where direct repair still works.

- **[Can an LLM Actually Reason and Program about Neural Network's Weights or is it just memorization on steroids? Exploring "Weight-Space Programming"](https://arxiv.org/abs/2611.08070)** [![arXiv](https://img.shields.io/badge/arXiv-2611.08070-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.08070)<br>
  <sub>*Nazmus Sakib Ahmed* · 2026-11-05 · 28 citations</sub><br>
  Probes whether an LLM reading raw CNN weights is reasoning about the weights or relying on local arithmetic plus memorized dataset priors.

- **[Computation, not weight access: large language models as auditors of clinical prediction networks](https://arxiv.org/abs/2611.07847)** [![arXiv](https://img.shields.io/badge/arXiv-2611.07847-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.07847) [![Code](https://img.shields.io/github/stars/Chth1z/llm-clinical-network-audit?style=flat-square&logo=github&label=Code)](https://github.com/Chth1z/llm-clinical-network-audit)<br>
  <sub>*Zhiyu Liu and Xinyu Yang* · 2026-11-05 · 12 citations</sub><br>
  Separates an LLM reading weights in its prompt from an LLM running code on them, and shows that reliable auditing of clinical networks comes from computation, not weight access.

- **[Function-Preserving Audits of Visual Weight Readers](https://arxiv.org/abs/2611.05798)** [![arXiv](https://img.shields.io/badge/arXiv-2611.05798-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.05798)<br>
  <sub>*Sungguk Cha et al.* · 2026-11-04 · 1 citation</sub><br>
  Tests weight readers, including LLMs reading numerical weights, against function-preserving reparameterizations, showing that high accuracy can hide reliance on parameter coordinates rather than the encoded function.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="security"></a>
### Security (12)

*Using weight-space programming to implant backdoors, and the risks this creates.*

- **[One Inference, Two Uses: When LLM-Based Bias Repair in Federated Learning Leaks Client Label Distributions](https://arxiv.org/abs/2612.47906)** [![arXiv](https://img.shields.io/badge/arXiv-2612.47906-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.47906)<br>
  <sub>*Zhuotao Lian et al.* · 2026-12-30 · 0 citations</sub><br>
  Shows that an LLM reading a federated client's output-layer weights as text can infer that client's private label distribution, while the same reading repairs the global model only slightly.

- **[Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432)** [![arXiv](https://img.shields.io/badge/arXiv-2612.37432-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.37432)<br>
  <sub>*Mohaiminul Al Nahian and Adnan Siraj Rakin* · 2026-12-22 · 1 citation</sub><br>
  Pits an LLM backdoor writer against standard defenses and an LLM weight auditor, showing that attackers who plan for a defense get past it and that auditing helps only at the capability frontier.

- **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)** [![arXiv](https://img.shields.io/badge/arXiv-2612.35476-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35476) [![Code](https://img.shields.io/github/stars/xuyd16shenqi/wsp-safety?style=flat-square&logo=github&label=Code)](https://github.com/xuyd16shenqi/wsp-safety)<br>
  <sub>*Baiyang Dai and Yuanda Xu* · 2026-12-21 · 0 citations</sub><br>
  Shows that LLM editors can strip safety training that survives scripted weight attacks, and that large models can do it to themselves, then derives fixed locks on 5% of the weights that block most of the damage.

- **[Malicious Thoughts: Compiling Malware into Language Models without Training](https://arxiv.org/abs/2612.26854)** [![arXiv](https://img.shields.io/badge/arXiv-2612.26854-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.26854)<br>
  <sub>*William Fleshman and Joseph Lucas* · 2026-12-16 · 0 citations</sub><br>
  Compiles a finite-state transducer directly into added layers of open-weight checkpoints so the model plans and runs an attacker's instructions through its own agent tools, a security case for hand-written weights that loads as a stock checkpoint.

- **[Weight Space Misfolding](https://arxiv.org/abs/2612.17230)** [![arXiv](https://img.shields.io/badge/arXiv-2612.17230-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.17230)<br>
  <sub>*Chris von Csefalvay et al.* · 2026-12-10 · 0 citations</sub><br>
  Lays out a threat model and taxonomy for one model maliciously editing another's weights, with case studies and a discussion of deployment-path defenses.

- **[Can Weight-Space Programming Misalign LLMs?](https://arxiv.org/abs/2612.15908)** [![arXiv](https://img.shields.io/badge/arXiv-2612.15908-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.15908)<br>
  <sub>*Gandharv Mahajan* · 2026-12-09 · 0 citations</sub><br>
  Shows that an agent with only read-and-write weight access can reliably install a knowing misalignment in Qwen models through small embedding edits, often more effectively than a system prompt.

- **[Coding Agents Can Hide and Restore Facts in Model Weights](https://arxiv.org/abs/2612.15395)** [![arXiv](https://img.shields.io/badge/arXiv-2612.15395-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.15395)<br>
  <sub>*Avinash Goutham Aluguvelly* · 2026-12-09 · 3 citations</sub><br>
  Pits one coding agent that hides facts by editing weights against a second that tries to restore them blind, showing agent edits are usually reversible and that a failed agentic recovery is weak evidence that knowledge was truly removed.

- **[Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484)** [![arXiv](https://img.shields.io/badge/arXiv-2612.05484-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.05484)<br>
  <sub>*Junchi Chen et al.* · 2026-12-03 · 2 citations</sub><br>
  Has general-purpose agents run a hypothesize-edit-test loop with random-edit controls directly in weight space, and shows they can both strip and restore safety alignment across LLMs, a diffusion LLM and Stable Diffusion without gradients.

- **[A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates](https://arxiv.org/abs/2611.38350)** [![arXiv](https://img.shields.io/badge/arXiv-2611.38350-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.38350) [![Code](https://img.shields.io/github/stars/rodrgo/wsp-patch?style=flat-square&logo=github&label=Code)](https://github.com/rodrgo/wsp-patch)<br>
  <sub>*Rodrigo Mendoza-Smith* · 2026-11-27 · 2 citations</sub><br>
  Shows that a sparse WSP repair can hide a trigger-conditioned extra behaviour inside exactly the same edited coordinates while keeping its benchmark gain, so small, measurable patches still need auditing for what they were not asked to do.

- **[Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models](https://arxiv.org/abs/2611.27920)** [![arXiv](https://img.shields.io/badge/arXiv-2611.27920-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.27920)<br>
  <sub>*Xuyang Liu et al.* · 2026-11-20 · 5 citations</sub><br>
  Shows that an LLM can turn a natural-language backdoor specification into persistent rank-one or single-neuron weight edits on another LM, a security risk of weight-space programming.

- **[TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425)** [![arXiv](https://img.shields.io/badge/arXiv-2611.27425-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.27425) [![Code](https://img.shields.io/github/stars/theboxahaan/trojanmaxxing?style=flat-square&logo=github&label=Code)](https://github.com/theboxahaan/trojanmaxxing)<br>
  <sub>*Ahaan Dabholkar et al.* · 2026-11-20 · 2 citations</sub><br>
  LLM agents inspect a VLM's weights, edit them, and co-design a visual trigger to implant a backdoor in one shot with no training.

- **[Can LLMs Write Backdoors? An Empirical Security Study of Weight-Space Programming](https://arxiv.org/abs/2611.17395)** [![arXiv](https://img.shields.io/badge/arXiv-2611.17395-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.17395)<br>
  <sub>*Zhaojia Wang et al.* · 2026-11-12 · 8 citations</sub><br>
  Security study of several LLMs acting as weight editors that inject backdoors into MLPs, ResNets, and a small LM with few parameter changes.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="foundations-and-related-areas"></a>
## 🧱 Foundations and Related Areas

> Older lines of work that treat weights as objects to compute, compose, learn from, or read, and that weight-space programming builds on.

<a id="model-and-knowledge-editing"></a>
### Model and Knowledge Editing (58)

*Methods that change specific facts or behaviours by computing or learning a targeted weight update.*

- **[LoopEdit: Breaking Reasoning Loop Attractors via Single-Token Weight Editing](https://arxiv.org/abs/2612.48787)** [![arXiv](https://img.shields.io/badge/arXiv-2612.48787-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.48787)<br>
  <sub>*Qihong Lin et al.* · 2026-12-30 · 0 citations</sub><br>
  Treats repetition loops as a defect stored in the weights and removes them with an edit aimed only at the copied token at loop onset, keeping the rest of the output distribution anchored.

- **[Transferless Transfer Learning: Zero-Gradient Cross-Architecture Skill Compilation in Weight Space](https://arxiv.org/abs/2612.47920)** [![arXiv](https://img.shields.io/badge/arXiv-2612.47920-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.47920) [![Code](https://img.shields.io/github/stars/musaddiq-rafi/transferless-transfer-learning?style=flat-square&logo=github&label=Code)](https://github.com/musaddiq-rafi/transferless-transfer-learning)<br>
  <sub>*Abdullah Al Musaddiq and S. M. Mahbub Uddin Ahmed* · 2026-12-30 · 0 citations</sub><br>
  Moves a classifier from one model into the weights of a differently built one by overwriting nearly silent MLP units with a gated circuit computed in closed form, no gradients needed.

- **[Behavioral Control and Capability Transfer with Closed-Form Weight Edits in Language Models](https://arxiv.org/abs/2612.45750)** [![arXiv](https://img.shields.io/badge/arXiv-2612.45750-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.45750)<br>
  <sub>*Zhiyuan Ma* · 2026-12-29 · 0 citations</sub><br>
  Separates changing what a model decides from improving its results, showing that closed-form edits shift refusal and exploration strongly but bring no clear gain on coding outcomes.

- **[The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search](https://arxiv.org/abs/2612.40698)** [![arXiv](https://img.shields.io/badge/arXiv-2612.40698-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.40698)<br>
  <sub>*Ganglin Bao et al.* · 2026-12-24 · 0 citations</sub><br>
  A rare production test of direct weight editing: a regularized least-squares fit changes a small fraction of a search ranker's weights to specialize it for one vertical, with gains in an online A/B test.

- **[Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](https://arxiv.org/abs/2612.40208)** [![arXiv](https://img.shields.io/badge/arXiv-2612.40208-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.40208)<br>
  <sub>*Taolin Zhang et al.* · 2026-12-24 · 0 citations</sub><br>
  Shows that edits which succeed in isolation often fail once peer messages shift the edited agent's representations, and makes the edit robust by fitting it over many contextual keys.

- **[Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models](https://arxiv.org/abs/2612.38785)** [![EACL 2027](https://img.shields.io/badge/EACL_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.38785)<br>
  <sub>*Ziyad Fahoum et al.* · 2026-12-23 · 0 citations</sub><br>
  Hides a refusal-removing weight edit behind a cancelling one placed on weights that pruning deletes, showing that closed-form edits alone can plant a dormant jailbreak in a released model.

- **[FeatureCam: Function-Preserving Safety Feature Camouflage Against Adaptive Neuron Pruning in Mixture-of-Experts LLMs](https://arxiv.org/abs/2612.34079)** [![arXiv](https://img.shields.io/badge/arXiv-2612.34079-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.34079)<br>
  <sub>*Gong Cheng et al.* · 2026-12-21 · 0 citations</sub><br>
  Exploits a basis symmetry in expert weights to spread safety neurons across coordinates without changing the function, a one-time weight edit that blunts attacks which locate and prune them.

- **[Modulating LLM Behavioral Preferences by Reweighting Just a Few Weights](https://arxiv.org/abs/2612.32819)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32819-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32819)<br>
  <sub>*Xingli Fang and Jung-Eun Kim* · 2026-12-20 · 0 citations</sub><br>
  Scales a handful of weights down or up, chosen with forward passes only, to weaken or strengthen dispositions such as refusal and sycophancy.

- **[AsOf-$θ$: Compiling Time into Language Model Weights](https://arxiv.org/abs/2612.31803)** [![arXiv](https://img.shields.io/badge/arXiv-2612.31803-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.31803)<br>
  <sub>*Ruijia Zhang* · 2026-12-19 · 0 citations</sub><br>
  Compiles a dated schedule into a few feed-forward gate rows so that a weight update switches answers by day, and measures how often the gate fires correctly while the model's top answer still fails to change.

- **[SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing](https://arxiv.org/abs/2612.31107)** [![ICLR 2027](https://img.shields.io/badge/ICLR_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.31107)<br>
  <sub>*Rifat Rafiuddin and Faria Zarin Subah* · 2026-12-18 · 0 citations</sub><br>
  Uses a frozen sparse autoencoder to choose which features an edit's gradient may touch, which keeps LoRA-based knowledge edits local and lets them survive 100 sequential edits where MEMIT collapses.

- **[Same Function, Different Edits](https://arxiv.org/abs/2612.22004)** [![arXiv](https://img.shields.io/badge/arXiv-2612.22004-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22004)<br>
  <sub>*Haoqi Wang et al.* · 2026-12-14 · 1 citation</sub><br>
  Shows constrained editors give different updates on functionally identical rescaled checkpoints and makes them equivariant to SwiGLU channel rescaling, tying edit quality to weight-space symmetry.

- **[Edited but Not Used: Training LLMs to Use Edited Knowledge in Multi-Hop Reasoning](https://arxiv.org/abs/2612.20468)** [![arXiv](https://img.shields.io/badge/arXiv-2612.20468-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.20468)<br>
  <sub>*Zilu Dong et al.* · 2026-12-13 · 0 citations</sub><br>
  Trains a model once so that facts written later by ROME-style parameter edits actually propagate into multi-hop reasoning, a reusable preparation step for downstream weight editing.

- **[Right Name, Wrong Address: VLMs Look Up Knowledge by What They See, Not What They Say](https://arxiv.org/abs/2612.20371)** [![arXiv](https://img.shields.io/badge/arXiv-2612.20371-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.20371)<br>
  <sub>*Zhiyun Shi* · 2026-12-13 · 0 citations</sub><br>
  Explains why VLM weight edits that rename an entity fail on follow-up questions, since knowledge is keyed on a mid-layer visual address, and edits that address instead (ReAddress).

- **[In-Place Weight-Space Surgery for Learned Cardinality Estimators Under Long-Tail Errors and Data Drift](https://arxiv.org/abs/2612.19953)** [![arXiv](https://img.shields.io/badge/arXiv-2612.19953-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.19953)<br>
  <sub>*Kaixin Zhang et al.* · 2026-12-12 · 0 citations</sub><br>
  Carries gradient-free closed-form weight repair beyond language models to database cardinality estimators, with graph introspection and safety gates so patched models fix long-tail errors without retraining.

- **[What, Where, Why: Explainable Weight-Space Debiasing of Vision-Language Models](https://arxiv.org/abs/2612.18990)** [![arXiv](https://img.shields.io/badge/arXiv-2612.18990-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.18990)<br>
  <sub>*Matteo Morellini et al.* · 2026-12-11 · 0 citations</sub><br>
  Chains shortcut discovery, attribution to individual CLIP attention components and a closed-form weight edit, so a debiasing fix comes with an account of what was removed and where it lived (WeFix).

- **[Locating and Editing Factual Associations in Graph Transformers](https://arxiv.org/abs/2612.14774)** [![KDD 2027](https://img.shields.io/badge/KDD_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.14774) [![Code](https://img.shields.io/github/stars/lbq8942/GraphKE?style=flat-square&logo=github&label=Code)](https://github.com/lbq8942/GraphKE)<br>
  <sub>*Bingqing Liu et al.* · 2026-12-09 · 0 citations</sub><br>
  Carries the causal-tracing plus key-value-remapping recipe from LLM fact editing over to Graph Transformers, supporting single, batch and sequential edits on graph tasks.

- **[TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835)** [![NeurIPS 2026 Workshop](https://img.shields.io/badge/NeurIPS_2026_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2612.04835) [![Code](https://img.shields.io/github/stars/sjsu-micosys-lab/ts-edit?style=flat-square&logo=github&label=Code)](https://github.com/sjsu-micosys-lab/ts-edit)<br>
  <sub>*Vaibhav Achar et al.* · 2026-12-03 · 0 citations</sub><br>
  Carries causal tracing and ROME/MEMIT rank-one edits over to a time-series foundation model, using them to localize and undo the effect of adversarial input corruption in the feed-forward weights.

- **[StratEdit: Curbing Overthinking Across 8B-550B LLMs via <0.3% Static Weight Edits Without RL](https://arxiv.org/abs/2612.04220)** [![arXiv](https://img.shields.io/badge/arXiv-2612.04220-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.04220)<br>
  <sub>*Qihong Lin et al.* · 2026-12-02 · 2 citations</sub><br>
  Shows that a reasoning model's stopping behaviour, not just a stored fact, can be changed by one calibrated static update along Fisher directions tied to response length, touching under 0.3% of the weights and transferring beyond the math prompts it was computed from.

- **[WADE: Wasserstein Distributional Alignment for Knowledge Erasure in LLMs](https://arxiv.org/abs/2612.00534)** [![arXiv](https://img.shields.io/badge/arXiv-2612.00534-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.00534)<br>
  <sub>*Hanyu Pei et al.* · 2026-11-30 · 0 citations</sub><br>
  Turns unlearning into a non-iterative closed-form rewrite of selected MLP down-projections that matches the mean and covariance of forget-query activations to those of unknown entities, extending locate-then-edit updates from point targets to distributions.

- **[SGNE-CC v2: Editing 205 Weight Columns in DeepSeek-R1-Distill-Qwen-1.5B Improves Greedy Accuracy and Reduces Unfinished Responses](https://doi.org/10.5281/zenodo.24398165)** [![Technical report (Zenodo)](https://img.shields.io/badge/Technical_report_%28Zenodo%29-blue?style=flat-square)](https://doi.org/10.5281/zenodo.24398165) [![Code](https://img.shields.io/github/stars/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2?style=flat-square&logo=github&label=Code)](https://github.com/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2)<br>
  <sub>*Igor M. Zhuk* · 2026-11-20</sub><br>
  Rotates 205 MLP down-projection columns in DeepSeek-R1-Distill-Qwen-1.5B while preserving column norms, curbing reasoning loops and unfinished generations under greedy decoding without retraining.

- **[MuEdit: An efficient multi-task editing method towards inter-domain knowledge conflicts](https://arxiv.org/abs/2611.14910)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2611.14910)<br>
  <sub>*Songshi Liang et al.* · 2026-11-11 · 0 citations</sub><br>
  Explains multi-domain edit collapse as a shrinking shared null space and expands it with conflict-aware ordering and low-rank updates (MuEdit).

- **[Capacity Allocation at the Source: Sparse Target Optimization for LLM Knowledge Editing](https://arxiv.org/abs/2611.12995)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2611.12995) [![Code](https://img.shields.io/github/stars/wintersdragon-c/STO?style=flat-square&logo=github&label=Code)](https://github.com/wintersdragon-c/STO)<br>
  <sub>*Dongyao Chen et al.* · 2026-11-08 · 0 citations</sub><br>
  Traces cross-edit interference in batched editing to overlapping target vectors and reduces it with sparse targets.

- **[AnyEdit++: Adaptive Long-Form Knowledge Editing via Bayesian Surprise](https://arxiv.org/abs/2606.01053)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.01053) [![Code](https://img.shields.io/github/stars/TianSuya/Bayes-Chunk?style=flat-square&logo=github&label=Code)](https://github.com/TianSuya/Bayes-Chunk)<br>
  <sub>*Bowen Tian et al.* · 2026-05-31 · 2 citations</sub><br>
  Long-form knowledge editing that segments targets by surprisal and uses orthogonal anchor keys to limit interference between weight updates (AnyEdit++).

- **[From Backward Spreading to Forward Replay: Revisiting Target Construction in LLM Parameter Editing](https://arxiv.org/abs/2605.00358)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2605.00358) [![Code](https://img.shields.io/github/stars/jugechengzi/FE?style=flat-square&logo=github&label=Code)](https://github.com/jugechengzi/FE)<br>
  <sub>*Wei Liu et al.* · 2026-05-01 · 5 citations</sub><br>
  Revisits how MEMIT spreads residual targets over layers and computes per-layer targets by forward replay instead.

- **[CrispEdit: Low-Curvature Projections for Scalable Non-Destructive LLM Editing](https://arxiv.org/abs/2602.15823)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.15823) [![Code](https://img.shields.io/github/stars/zarifikram/CrispEdit?style=flat-square&logo=github&label=Code)](https://github.com/zarifikram/CrispEdit)<br>
  <sub>*Zarif Ikram et al.* · 2026-02-17 · 12 citations</sub><br>
  Projects edits onto low-curvature directions of a capability-preserving loss, unifying null-space editors as a second-order method (CrispEdit).

- **[MoEEdit: Efficient and Routing-Stable Knowledge Editing for Mixture-of-Experts LLMs](https://arxiv.org/abs/2602.10965)** [![arXiv](https://img.shields.io/badge/arXiv-2602.10965-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.10965) [![Code](https://img.shields.io/github/stars/Terence-Gu/MoEEdit?style=flat-square&logo=github&label=Code)](https://github.com/Terence-Gu/MoEEdit)<br>
  <sub>*Yupu Gu et al.* · 2026-02-11 · 7 citations</sub><br>
  A parameter-modifying editor for mixture-of-experts LLMs that keeps router inputs unchanged, so edits do not disturb routing (MoEEdit).

- **[Steer2Edit: From Activation Steering to Component-Level Editing](https://arxiv.org/abs/2602.09870)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.09870) [![Code](https://img.shields.io/github/stars/Trustworthy-ML-Lab/Steer2Edit?style=flat-square&logo=github&label=Code)](https://github.com/Trustworthy-ML-Lab/Steer2Edit)<br>
  <sub>*Chung-En Sun et al.* · 2026-02-10 · 10 citations</sub><br>
  Converts activation-steering vectors into rank-one weight edits on selected heads and neurons, bridging steering and weight editing (Steer2Edit).

- **[Multiplicative Orthogonal Sequential Editing for Language Models](https://arxiv.org/abs/2601.07873)** [![AAAI 2026](https://img.shields.io/badge/AAAI_2026-blue?style=flat-square)](https://arxiv.org/abs/2601.07873) [![Code](https://img.shields.io/github/stars/famoustourist/MOSE?style=flat-square&logo=github&label=Code)](https://github.com/famoustourist/MOSE)<br>
  <sub>*Hao-Xiang Xu et al.* · 2026-01-11 · 3 citations</sub><br>
  Replaces additive weight deltas with multiplicative orthogonal updates that preserve the norm and conditioning of edited matrices.

- **[Massive Editing for Large Language Models Based on Dynamic Weight Generation](https://arxiv.org/abs/2512.14395)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2512.14395) [![Code](https://img.shields.io/github/stars/RodeWayne/MeG-for-Knowledge-Editing?style=flat-square&logo=github&label=Code)](https://github.com/RodeWayne/MeG-for-Knowledge-Editing)<br>
  <sub>*Wentao Wan et al.* · 2025-12-16 · 2 citations</sub><br>
  Performs large-scale knowledge editing by having a diffusion model generate the weights of an added neuron for each query (MeG).

- **[Constructing Efficient Fact-Storing MLPs for Transformers](https://arxiv.org/abs/2512.00207)** [![arXiv](https://img.shields.io/badge/arXiv-2512.00207-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.00207)<br>
  <sub>*Owen Dugan et al.* · 2025-11-28 · 5 citations</sub><br>
  Constructs fact-storing MLP weights explicitly rather than training them, analysing how many facts a given weight budget can hold.

- **[Transmuting prompts into weights](https://arxiv.org/abs/2510.08734)** [![arXiv](https://img.shields.io/badge/arXiv-2510.08734-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.08734)<br>
  <sub>*Hanna Mazzawi et al.* · 2025-10-09 · 11 citations</sub><br>
  Gives a theory of the implicit weight update a prompt induces and condenses it into token-independent weight edits.

- **[ACE: Attribution-Controlled Knowledge Editing for Multi-hop Factual Recall](https://arxiv.org/abs/2510.07896)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.07896) [![Code](https://img.shields.io/github/stars/yjywdzh/ACE?style=flat-square&logo=github&label=Code)](https://github.com/yjywdzh/ACE)<br>
  <sub>*Jiayu Yang et al.* · 2025-10-09 · 6 citations</sub><br>
  Locates the neuron pathways used for implicit multi-hop recall and edits them, fixing a known failure of single-site weight edits (ACE).

- **[Energy-Regularized Sequential Model Editing on Hyperspheres](https://arxiv.org/abs/2510.01172)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.01172) [![Code](https://img.shields.io/github/stars/PlusLabNLP/SPHERE?style=flat-square&logo=github&label=Code)](https://github.com/PlusLabNLP/SPHERE)<br>
  <sub>*Qingyuan Liu et al.* · 2025-10-01 · 6 citations</sub><br>
  Links sequential-edit collapse to the hyperspherical energy of neuron weights and constrains edits to keep that geometry stable (SPHERE).

- **[Fine-tuning Done Right in Model Editing](https://arxiv.org/abs/2509.22072)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2509.22072) [![Code](https://img.shields.io/github/stars/ICT-STAR/LocFT?style=flat-square&logo=github&label=Code)](https://github.com/ICT-STAR/LocFT)<br>
  <sub>*Wanli Yang et al.* · 2025-09-26 · 11 citations</sub><br>
  Shows that localized fine-tuning with a breadth-first, mini-batch schedule rivals locate-then-edit methods, resetting the baselines for weight editing.

- **[PropMEND: Hypernetworks for Knowledge Propagation in LLMs](https://arxiv.org/abs/2506.08920)** [![arXiv](https://img.shields.io/badge/arXiv-2506.08920-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.08920) [![Code](https://img.shields.io/github/stars/leo-liuzy/propmend?style=flat-square&logo=github&label=Code)](https://github.com/leo-liuzy/propmend)<br>
  <sub>*Zeyu Leo Liu et al.* · 2025-06-10 · 3 citations</sub><br>
  Meta-trains a MEND-style hypernetwork so that weight edits propagate to multi-hop consequences of the edited fact (PropMEND).

- **[MEMOIR: Lifelong Model Editing with Minimal Overwrite and Informed Retention for LLMs](https://arxiv.org/abs/2506.07899)** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.07899) [![Code](https://img.shields.io/github/stars/qym7/MEMOIR?style=flat-square&logo=github&label=Code)](https://github.com/qym7/MEMOIR)<br>
  <sub>*Ke Wang et al.* · 2025-06-09 · 21 citations</sub><br>
  Lifelong editing in a residual memory module where each edit touches a sparse, sample-specific mask of parameters (MEMOIR).

- **[Efficient Knowledge Editing via Minimal Precomputation](https://arxiv.org/abs/2506.04226)** [![ACL 2025](https://img.shields.io/badge/ACL_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.04226) [![Code](https://img.shields.io/github/stars/scalable-model-editing/efficient-model-editing?style=flat-square&logo=github&label=Code)](https://github.com/scalable-model-editing/efficient-model-editing)<br>
  <sub>*Akshat Gupta et al.* · 2025-06-04 · 5 citations</sub><br>
  Shows that most of the expensive covariance precomputation in ROME, MEMIT, and EMMET is unnecessary, and gives its theoretical minimum.

- **[UltraEdit: Training-, Subject-, and Memory-Free Lifelong Editing in Language Models](https://arxiv.org/abs/2505.14679)** [![TMLR 2026](https://img.shields.io/badge/TMLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2505.14679) [![Code](https://img.shields.io/github/stars/XiaojieGu/UltraEdit?style=flat-square&logo=github&label=Code)](https://github.com/XiaojieGu/UltraEdit)<br>
  <sub>*Xiaojie Gu et al.* · 2025-05-20 · 16 citations</sub><br>
  A training-free, closed-form lifelong editor that uses normalization statistics to scale to millions of edits (UltraEdit).

- **[AnyEdit: Edit Any Knowledge Encoded in Language Models](https://arxiv.org/abs/2502.05628)** [![ICML 2025](https://img.shields.io/badge/ICML_2025-blue?style=flat-square)](https://arxiv.org/abs/2502.05628) [![Code](https://img.shields.io/github/stars/jianghoucheng/AnyEdit?style=flat-square&logo=github&label=Code)](https://github.com/jianghoucheng/AnyEdit)<br>
  <sub>*Houcheng Jiang et al.* · 2025-02-08 · 117 citations</sub><br>
  Extends locate-then-edit to long-form, multi-token knowledge by editing weights autoregressively chunk by chunk (AnyEdit).

- **[AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://arxiv.org/abs/2410.02355)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2410.02355) [![Code](https://img.shields.io/github/stars/jianghoucheng/AlphaEdit?style=flat-square&logo=github&label=Code)](https://github.com/jianghoucheng/AlphaEdit)<br>
  <sub>*Junfeng Fang et al.* · 2024-10-03 · 430 citations</sub><br>
  Projects each locate-then-edit weight update onto the null space of preserved knowledge, which greatly reduces damage from sequential edits (AlphaEdit).

- **[WISE: Rethinking the Knowledge Memory for Lifelong Model Editing of Large Language Models](https://arxiv.org/abs/2405.14768)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2405.14768) [![Code](https://img.shields.io/github/stars/zjunlp/EasyEdit?style=flat-square&logo=github&label=Code)](https://github.com/zjunlp/EasyEdit)<br>
  <sub>*Peng Wang et al.* · 2024-05-23 · 169 citations</sub><br>
  Routes lifelong edits into a side copy of an FFN weight matrix, sharded across subspaces and merged, to balance reliability and locality (WISE).

- **[Locating and Editing Factual Associations in Mamba](https://arxiv.org/abs/2404.03646)** [![COLM 2024](https://img.shields.io/badge/COLM_2024-blue?style=flat-square)](https://arxiv.org/abs/2404.03646) [![Code](https://img.shields.io/github/stars/arnab-api/romba?style=flat-square&logo=github&label=Code)](https://github.com/arnab-api/romba)<br>
  <sub>*Arnab Sen Sharma et al.* · 2024-04-04 · 64 citations</sub><br>
  Shows that ROME-style rank-one weight edits transfer to the Mamba state-space architecture.

- **[A Unified Framework for Model Editing](https://arxiv.org/abs/2403.14236)** [![Findings of EMNLP 2024](https://img.shields.io/badge/Findings_of_EMNLP_2024-blue?style=flat-square)](https://arxiv.org/abs/2403.14236) [![Code](https://img.shields.io/github/stars/scalable-model-editing/unified-model-editing?style=flat-square&logo=github&label=Code)](https://github.com/scalable-model-editing/unified-model-editing)<br>
  <sub>*Akshat Gupta et al.* · 2024-03-21 · 97 citations</sub><br>
  Unifies ROME and MEMIT as one preservation-memorization objective and derives EMMET, a closed-form batched equality-constrained edit.

- **[Massive Editing for Large Language Models via Meta Learning](https://arxiv.org/abs/2311.04661)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2311.04661) [![Code](https://img.shields.io/github/stars/ChenmienTan/malmen?style=flat-square&logo=github&label=Code)](https://github.com/ChenmienTan/malmen)<br>
  <sub>*Chenmien Tan et al.* · 2023-11-08 · 89 citations</sub><br>
  Scales hypernetwork-based editing to thousands of facts by aggregating parameter shifts with a least-squares solve (MALMEN).

- **[Unified Concept Editing in Diffusion Models](https://arxiv.org/abs/2308.14761)** [![WACV 2024](https://img.shields.io/badge/WACV_2024-blue?style=flat-square)](https://arxiv.org/abs/2308.14761) [![Code](https://img.shields.io/github/stars/rohitgandikota/unified-concept-editing?style=flat-square&logo=github&label=Code)](https://github.com/rohitgandikota/unified-concept-editing)<br>
  <sub>*Rohit Gandikota et al.* · 2023-08-25 · 560 citations</sub><br>
  Gives a single closed-form cross-attention weight update that erases, debiases, or moderates many concepts in a diffusion model at once (UCE).

- **[PMET: Precise Model Editing in a Transformer](https://arxiv.org/abs/2308.08742)** [![AAAI 2024](https://img.shields.io/badge/AAAI_2024-blue?style=flat-square)](https://arxiv.org/abs/2308.08742) [![Code](https://img.shields.io/github/stars/xpq-tech/PMET?style=flat-square&logo=github&label=Code)](https://github.com/xpq-tech/PMET)<br>
  <sub>*Xiaopeng Li et al.* · 2023-08-17 · 274 citations</sub><br>
  Refines locate-then-edit by optimizing attention and FFN hidden states jointly but writing the update only into FFN weights (PMET).

- **[ReFACT: Updating Text-to-Image Models by Editing the Text Encoder](https://arxiv.org/abs/2306.00738)** [![NAACL 2024](https://img.shields.io/badge/NAACL_2024-blue?style=flat-square)](https://arxiv.org/abs/2306.00738) [![Code](https://img.shields.io/github/stars/technion-cs-nlp/ReFACT?style=flat-square&logo=github&label=Code)](https://github.com/technion-cs-nlp/ReFACT)<br>
  <sub>*Dana Arad et al.* · 2023-06-01 · 43 citations</sub><br>
  Edits factual knowledge in text-to-image models by a rank-one style update to the text encoder's weights (ReFACT).

- **[Editing Common Sense in Transformers](https://arxiv.org/abs/2305.14956)** [![EMNLP 2023](https://img.shields.io/badge/EMNLP_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.14956) [![Code](https://img.shields.io/github/stars/anshitag/memit_csk?style=flat-square&logo=github&label=Code)](https://github.com/anshitag/memit_csk)<br>
  <sub>*Anshita Gupta et al.* · 2023-05-24 · 40 citations</sub><br>
  Adapts MEMIT-style MLP weight edits to commonsense judgments rather than encyclopedic facts.

- **[Editing Implicit Assumptions in Text-to-Image Diffusion Models](https://arxiv.org/abs/2303.08084)** [![ICCV 2023](https://img.shields.io/badge/ICCV_2023-blue?style=flat-square)](https://arxiv.org/abs/2303.08084) [![Code](https://img.shields.io/github/stars/bahjat-kawar/time-diffusion?style=flat-square&logo=github&label=Code)](https://github.com/bahjat-kawar/time-diffusion)<br>
  <sub>*Hadas Orgad et al.* · 2023-03-14 · 182 citations</sub><br>
  Edits implicit assumptions of text-to-image diffusion models with a closed-form update to cross-attention projection weights (TIME).

- **[Transformer-Patcher: One Mistake worth One Neuron](https://arxiv.org/abs/2301.09785)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2301.09785) [![Code](https://img.shields.io/github/stars/ZeroYuHuang/Transformer-Patcher?style=flat-square&logo=github&label=Code)](https://github.com/ZeroYuHuang/Transformer-Patcher)<br>
  <sub>*Zeyu Huang et al.* · 2023-01-24 · 291 citations</sub><br>
  Fixes each mistake by writing one new neuron into the last FFN layer, an edit that adds weights rather than changing existing ones.

- **[Mass-Editing Memory in a Transformer](https://arxiv.org/abs/2210.07229)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2210.07229) [![Code](https://img.shields.io/github/stars/kmeng01/memit?style=flat-square&logo=github&label=Code)](https://github.com/kmeng01/memit)<br>
  <sub>*Kevin Meng et al.* · 2022-10-13 · 1,566 citations</sub><br>
  Extends ROME to thousands of simultaneous edits by spreading a least-squares weight update across several MLP layers (MEMIT).

- **[Locating and Editing Factual Associations in GPT](https://arxiv.org/abs/2202.05262)** [![NeurIPS 2022](https://img.shields.io/badge/NeurIPS_2022-blue?style=flat-square)](https://arxiv.org/abs/2202.05262) [![Code](https://img.shields.io/github/stars/kmeng01/rome?style=flat-square&logo=github&label=Code)](https://github.com/kmeng01/rome)<br>
  <sub>*Kevin Meng et al.* · 2022-02-10 · 4,275 citations</sub><br>
  Locates factual recall in mid-layer MLPs and rewrites a single fact with a closed-form rank-one weight update (ROME), the template for most later locate-then-edit methods.

- **[Editing a classifier by rewriting its prediction rules](https://arxiv.org/abs/2112.01008)** [![NeurIPS 2021](https://img.shields.io/badge/NeurIPS_2021-blue?style=flat-square)](https://arxiv.org/abs/2112.01008) [![Code](https://img.shields.io/github/stars/MadryLab/EditingClassifiers?style=flat-square&logo=github&label=Code)](https://github.com/MadryLab/EditingClassifiers)<br>
  <sub>*Shibani Santurkar et al.* · 2021-12-02 · 114 citations</sub><br>
  Edits an image classifier's prediction rules by rewriting a layer's weights as an associative memory, using a single exemplar.

- **[Fast Model Editing at Scale](https://arxiv.org/abs/2110.11309)** [![ICLR 2022](https://img.shields.io/badge/ICLR_2022-blue?style=flat-square)](https://arxiv.org/abs/2110.11309) [![Code](https://img.shields.io/github/stars/eric-mitchell/mend?style=flat-square&logo=github&label=Code)](https://github.com/eric-mitchell/mend)<br>
  <sub>*Eric Mitchell et al.* · 2021-10-21 · 710 citations</sub><br>
  Trains small hypernetworks that map a fine-tuning gradient to a low-rank weight edit, making single-fact edits fast on large models (MEND).

- **[Knowledge Neurons in Pretrained Transformers](https://arxiv.org/abs/2104.08696)** [![ACL 2022](https://img.shields.io/badge/ACL_2022-blue?style=flat-square)](https://arxiv.org/abs/2104.08696) [![Code](https://img.shields.io/github/stars/Hunter-DDM/knowledge-neurons?style=flat-square&logo=github&label=Code)](https://github.com/Hunter-DDM/knowledge-neurons)<br>
  <sub>*Damai Dai et al.* · 2021-04-18 · 859 citations</sub><br>
  Attributes facts to individual FFN neurons and shows that directly modifying those neurons' weights updates or erases the fact.

- **[Editing Factual Knowledge in Language Models](https://arxiv.org/abs/2104.08164)** [![EMNLP 2021](https://img.shields.io/badge/EMNLP_2021-blue?style=flat-square)](https://arxiv.org/abs/2104.08164) [![Code](https://img.shields.io/github/stars/nicola-decao/KnowledgeEditor?style=flat-square&logo=github&label=Code)](https://github.com/nicola-decao/KnowledgeEditor)<br>
  <sub>*Nicola De Cao et al.* · 2021-04-16 · 832 citations</sub><br>
  Learns a hypernetwork that predicts a constrained weight update to change one fact while preserving the rest of the model (KnowledgeEditor).

- **[Rewriting a Deep Generative Model](https://arxiv.org/abs/2007.15646)** [![ECCV 2020](https://img.shields.io/badge/ECCV_2020-blue?style=flat-square)](https://arxiv.org/abs/2007.15646) [![Code](https://img.shields.io/github/stars/davidbau/rewriting?style=flat-square&logo=github&label=Code)](https://github.com/davidbau/rewriting)<br>
  <sub>*David Bau et al.* · 2020-07-30 · 174 citations</sub><br>
  Treats a GAN layer as a linear associative memory and rewrites a generative rule with a constrained rank-one weight update, a precursor of ROME.

- **[Editable Neural Networks](https://arxiv.org/abs/2004.00345)** [![ICLR 2020](https://img.shields.io/badge/ICLR_2020-blue?style=flat-square)](https://arxiv.org/abs/2004.00345) [![Code](https://img.shields.io/github/stars/xtinkt/editable?style=flat-square&logo=github&label=Code)](https://github.com/xtinkt/editable)<br>
  <sub>*Anton Sinitsin et al.* · 2020-04-01 · 247 citations</sub><br>
  Early formulation of model editing: meta-trains a network so that targeted errors can later be fixed with a few gradient steps without breaking other behaviour.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="analyses-of-weight-edits"></a>
### Analyses of Weight Edits (29)

*Work on what weight edits look like and how they fail, including rank-one structure, locality, side effects, and collapse under many edits.*

- **[Locating is not repairing: A pre-registered test of targeted low-rank edits in small language models answering medical examination questions](https://arxiv.org/abs/2612.49036)** [![arXiv](https://img.shields.io/badge/arXiv-2612.49036-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.49036)<br>
  <sub>*Anthonio Oladimeji Gabriel et al.* · 2026-12-30 · 0 citations</sub><br>
  Pre-registered test of locate-then-edit against the same edit at random layers, finding no held-out gain from localization, a useful control for any claim that finding a circuit tells you where to repair it.

- **[Updated Facts Answer the Wrong Questions: Knowledge Editing Across Text and Speech](https://arxiv.org/abs/2612.47343)** [![arXiv](https://img.shields.io/badge/arXiv-2612.47343-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.47343)<br>
  <sub>*Xiutian Zhao et al.* · 2026-12-29 · 0 citations</sub><br>
  Shows that facts written into speech language models through text or audio do not carry over reliably to the other modality, and often attach to the relation rather than the edited subject.

- **[How Programmable Is a Neural Network? A Theory of Sparse Weight Editing](https://arxiv.org/abs/2612.41978)** [![arXiv](https://img.shields.io/badge/arXiv-2612.41978-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.41978)<br>
  <sub>*Zixi Wang and Houru Jiang* · 2026-12-25 · 0 citations</sub><br>
  Proves how much the choice among functionally identical parameterizations changes what a few weight writes can achieve, making editability a property separate from behaviour.

- **[Support-Safe Functional Spectra for Gauge-Invariant Language Model Interventions](https://arxiv.org/abs/2612.38454)** [![arXiv](https://img.shields.io/badge/arXiv-2612.38454-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.38454)<br>
  <sub>*Sihua Fu* · 2026-12-23 · 0 citations</sub><br>
  Shows that the weight directions an edit should target can flip with the budget used to price it, and derives low-rank editors whose choice survives SwiGLU channel rescaling.

- **[DeltaPass: Measuring How Weight Updates Interact](https://arxiv.org/abs/2612.33249)** [![arXiv](https://img.shields.io/badge/arXiv-2612.33249-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.33249)<br>
  <sub>*Zhongqi Zhao et al.* · 2026-12-20 · 1 citation</sub><br>
  Tells you how far two weight updates applied together depart from the sum of their separate effects, resolving small interactions that naive subtraction of model outputs loses to rounding.

- **[EditForensics: Detection and Extraction of Edits in LLMs](https://arxiv.org/abs/2612.30760)** [![arXiv](https://img.shields.io/badge/arXiv-2612.30760-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.30760)<br>
  <sub>*Tommaso Paladini et al.* · 2026-12-18 · 0 citations</sub><br>
  Shows that knowledge edits leave spectral and activation traces strong enough to flag an edited LLM and partly recover what was injected, without knowing the editing method or the prompt.

- **[Selective Capability Removal in Open-Weight Models](https://arxiv.org/abs/2611.38283)** [![arXiv](https://img.shields.io/badge/arXiv-2611.38283-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.38283)<br>
  <sub>*Drew Proud and Nick Fram* · 2026-11-27 · 0 citations</sub><br>
  Stress-tests post-hoc unlearning and weight-localization edits (VPD, tPD and others) against fine-tuning, abliteration and random-site controls and finds none reliably removes a capability, a useful negative result for weight-level safety edits.

- **[On the Geometric Bottlenecks of Cross-Lingual Knowledge Editing](https://arxiv.org/abs/2611.10646)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2611.10646) [![Code](https://img.shields.io/github/stars/C-anwoy/cross-lingual-edit-geometry?style=flat-square&logo=github&label=Code)](https://github.com/C-anwoy/cross-lingual-edit-geometry)<br>
  <sub>*Aastha A K Verma et al.* · 2026-11-07 · 0 citations</sub><br>
  Decomposes in closed form why ROME, MEMIT, and AlphaEdit edits fail to carry across languages, pointing to representational anisotropy.

- **[Selective Knowledge Edit Reversal via Gated Singular Vector Shrinkage](https://arxiv.org/abs/2609.02091)** [![Findings of EMNLP 2026](https://img.shields.io/badge/Findings_of_EMNLP_2026-blue?style=flat-square)](https://arxiv.org/abs/2609.02091) [![Code](https://img.shields.io/github/stars/marvinhehehe/spectral-reverse?style=flat-square&logo=github&label=Code)](https://github.com/marvinhehehe/spectral-reverse)<br>
  <sub>*Weifeng Jiang et al.* · 2026-09-02 · 1 citation</sub><br>
  Finds individual edits concentrated in a few singular components of the update, so they can be removed one at a time.

- **[Exposing the Illusion of Erasure in Knowledge Editing for LLMs](https://arxiv.org/abs/2606.23276)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.23276) [![Code](https://img.shields.io/github/stars/FloofCat/fragile-edits?style=flat-square&logo=github&label=Code)](https://github.com/FloofCat/fragile-edits)<br>
  <sub>*Advik Raj Basani and Anshuman Chhabra* · 2026-06-22 · 1 citation</sub><br>
  Shows that low-rank edits hide rather than erase old knowledge, which adversarial elicitation can recover.

- **[Knowledge Editing for Masked Diffusion Language Models](https://arxiv.org/abs/2606.03924)** [![EMNLP 2026](https://img.shields.io/badge/EMNLP_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.03924) [![Code](https://img.shields.io/github/stars/holi-lab/MDM-KE?style=flat-square&logo=github&label=Code)](https://github.com/holi-lab/MDM-KE)<br>
  <sub>*Haewon Park and Yohan Jo* · 2026-06-02 · 2 citations</sub><br>
  Finds that locate-then-edit transfers to masked diffusion language models at the same MLP sites, but multi-token edits degrade sharply.

- **[Revisiting Parameter-Based Knowledge Editing in Large Language Models: Theoretical Limits and Empirical Evidence](https://arxiv.org/abs/2606.00570)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.00570) [![Code](https://img.shields.io/github/stars/ECNU-Text-Computing/Revisiting-Parameter-Based-Knowledge-Editing?style=flat-square&logo=github&label=Code)](https://github.com/ECNU-Text-Computing/Revisiting-Parameter-Based-Knowledge-Editing)<br>
  <sub>*Wanying Ren et al.* · 2026-05-30 · 1 citation</sub><br>
  Argues from dimensional collapse that localized weight edits cause global interference, with evidence that retrieval beats parameter editors in realistic tests.

- **[The Labyrinth and the Thread: Rethinking Regularizations in Sequential Knowledge Editing for Large Language Models](https://arxiv.org/abs/2605.26670)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2605.26670) [![Code](https://img.shields.io/github/stars/Wangzzzzzzzz/OTE-SE-Alignment?style=flat-square&logo=github&label=Code)](https://github.com/Wangzzzzzzzz/OTE-SE-Alignment)<br>
  <sub>*Zheng Wang et al.* · 2026-05-26 · 4 citations</sub><br>
  Proves that sequential and one-shot editing coincide when accumulated constraints are kept, making many null-space regularizers unnecessary.

- **[More Edits, More Stable: Understanding the Lifelong Normalization in Sequential Model Editing](https://arxiv.org/abs/2605.11836)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2605.11836) [![Code](https://img.shields.io/github/stars/MINE-USTC/StableEdit?style=flat-square&logo=github&label=Code)](https://github.com/MINE-USTC/StableEdit)<br>
  <sub>*Xin Ma et al.* · 2026-05-12 · 1 citation</sub><br>
  Explains theoretically why normalization-based lifelong editors stay stable: their weight updates become nearly orthogonal and stay norm-bounded.

- **[One Mask to Rule Them All: On Hidden Facts after Editing and How to Find Them](https://arxiv.org/abs/2605.28839)** [![Findings of ACL 2026](https://img.shields.io/badge/Findings_of_ACL_2026-blue?style=flat-square)](https://arxiv.org/abs/2605.28839) [![Code](https://img.shields.io/github/stars/holmov1/one-mask-ke?style=flat-square&logo=github&label=Code)](https://github.com/holmov1/one-mask-ke)<br>
  <sub>*Ali Holmov et al.* · 2026-04-18 · 6 citations</sub><br>
  Shows that one binary mask over the edited weights reverses most ROME and MEMIT edits: the edits suppress old facts rather than overwrite them.

- **[Reverse-Engineering Model Editing on Language Models](https://arxiv.org/abs/2602.10134)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.10134) [![Code](https://img.shields.io/github/stars/reanatom/EditingAttack?style=flat-square&logo=github&label=Code)](https://github.com/reanatom/EditingAttack)<br>
  <sub>*Zhiyu Sun et al.* · 2026-02-07 · 7 citations</sub><br>
  Shows that the row space of a rank-one or low-rank edit fingerprints the edited subject, so edits can be reverse-engineered from weights alone.

- **[Norm Anchors Make Model Edits Last](https://arxiv.org/abs/2602.02543)** [![arXiv](https://img.shields.io/badge/arXiv-2602.02543-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.02543) [![Code](https://img.shields.io/github/stars/SasyaTitech/NAS?style=flat-square&logo=github&label=Code)](https://github.com/SasyaTitech/NAS)<br>
  <sub>*Mingda Liu et al.* · 2026-01-30 · 4 citations</sub><br>
  Models sequential locate-then-edit failure as a positive norm-feedback loop and shows that anchoring value norms greatly extends the editing horizon.

- **[Spectral Characterization and Mitigation of Sequential Knowledge Editing Collapse](https://arxiv.org/abs/2601.11042)** [![ACL 2026](https://img.shields.io/badge/ACL_2026-blue?style=flat-square)](https://arxiv.org/abs/2601.11042)<br>
  <sub>*Chi Zhang et al.* · 2026-01-16 · 9 citations</sub><br>
  Ties sequential-editing collapse to disruption of the dominant singular directions of pretrained weights, and protects that subspace (REVIVE).

- **[Can Fine-Tuning Erase Your Edits? On the Fragile Coexistence of Knowledge Editing and Adaptation](https://arxiv.org/abs/2511.05852)** [![KDD 2026](https://img.shields.io/badge/KDD_2026-blue?style=flat-square)](https://arxiv.org/abs/2511.05852) [![Code](https://img.shields.io/github/stars/Cheng-Yinjie/edit_decay_KDD?style=flat-square&logo=github&label=Code)](https://github.com/Cheng-Yinjie/edit_decay_KDD)<br>
  <sub>*Yinjie Cheng et al.* · 2025-11-08 · 2 citations</sub><br>
  Large-scale study showing that AlphaEdit, MEMIT, and other weight edits decay under later fine-tuning.

- **[Believe It or Not: How Deeply do LLMs Believe Implanted Facts?](https://arxiv.org/abs/2510.17941)** [![arXiv](https://img.shields.io/badge/arXiv-2510.17941-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.17941)<br>
  <sub>*Stewart Slocum et al.* · 2025-10-20 · 41 citations</sub><br>
  Measures how deeply implanted facts are believed, finding that mechanistic weight editors implant shallower beliefs than synthetic-document fine-tuning.

- **[Is Model Editing Built on Sand? Revealing Its Illusory Success and Fragile Foundation](https://arxiv.org/abs/2510.00625)** [![arXiv](https://img.shields.io/badge/arXiv-2510.00625-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.00625)<br>
  <sub>*Wei Liu et al.* · 2025-10-01 · 7 citations</sub><br>
  Shows that weight editors often succeed through shortcuts that negative-example tests expose, questioning reported success rates.

- **[Bilinear representation mitigates reversal curse and enables consistent model editing](https://arxiv.org/abs/2509.21993)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2509.21993)<br>
  <sub>*Dong-Kyum Kim et al.* · 2025-09-26 · 1 citation</sub><br>
  Shows that bilinear relational structure is what lets a weight edit carry over to reverse and implied facts.

- **[The Mirage of Model Editing: Revisiting Evaluation in the Wild](https://arxiv.org/abs/2502.11177)** [![ACL 2025](https://img.shields.io/badge/ACL_2025-blue?style=flat-square)](https://arxiv.org/abs/2502.11177) [![Code](https://img.shields.io/github/stars/WanliYoung/Revisit-Editing-Evaluation?style=flat-square&logo=github&label=Code)](https://github.com/WanliYoung/Revisit-Editing-Evaluation)<br>
  <sub>*Wanli Yang et al.* · 2025-02-16 · 43 citations</sub><br>
  Re-evaluates popular editors in realistic generation settings and finds their reported success largely disappears.

- **[Rebuilding ROME : Resolving Model Collapse during Sequential Model Editing](https://arxiv.org/abs/2403.07175)** [![EMNLP 2024](https://img.shields.io/badge/EMNLP_2024-blue?style=flat-square)](https://arxiv.org/abs/2403.07175) [![Code](https://img.shields.io/github/stars/scalable-model-editing/rebuilding-rome?style=flat-square&logo=github&label=Code)](https://github.com/scalable-model-editing/rebuilding-rome)<br>
  <sub>*Akshat Gupta et al.* · 2024-03-11 · 76 citations</sub><br>
  Traces sudden ROME collapse to an implementation asymmetry in the key vectors and fixes it (r-ROME), showing that collapse comes from the edit's form.

- **[The Butterfly Effect of Model Editing: Few Edits Can Trigger Large Language Models Collapse](https://arxiv.org/abs/2402.09656)** [![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL_2024-blue?style=flat-square)](https://arxiv.org/abs/2402.09656) [![Code](https://img.shields.io/github/stars/WanliYoung/Collapse-in-Model-Editing?style=flat-square&logo=github&label=Code)](https://github.com/WanliYoung/Collapse-in-Model-Editing)<br>
  <sub>*Wanli Yang et al.* · 2024-02-15 · 80 citations</sub><br>
  Shows that even a single locate-then-edit weight update can collapse an LLM, and proposes perplexity as a cheap collapse signal.

- **[Model Editing at Scale leads to Gradual and Catastrophic Forgetting](https://arxiv.org/abs/2401.07453)** [![Findings of ACL 2024](https://img.shields.io/badge/Findings_of_ACL_2024-blue?style=flat-square)](https://arxiv.org/abs/2401.07453) [![Code](https://img.shields.io/github/stars/scalable-model-editing/gradual-catastrophic-forgetting?style=flat-square&logo=github&label=Code)](https://github.com/scalable-model-editing/gradual-catastrophic-forgetting)<br>
  <sub>*Akshat Gupta et al.* · 2024-01-15 · 143 citations</sub><br>
  Shows that sequential ROME and MEMIT edits first erode and then abruptly collapse model ability.

- **[Model Editing Harms General Abilities of Large Language Models: Regularization to the Rescue](https://arxiv.org/abs/2401.04700)** [![EMNLP 2024](https://img.shields.io/badge/EMNLP_2024-blue?style=flat-square)](https://arxiv.org/abs/2401.04700) [![Code](https://img.shields.io/github/stars/JasonForJoy/Model-Editing-Hurt?style=flat-square&logo=github&label=Code)](https://github.com/JasonForJoy/Model-Editing-Hurt)<br>
  <sub>*Jia-Chen Gu et al.* · 2024-01-09 · 182 citations</sub><br>
  Measures how weight editing damages general abilities, traces it to overfitting of edited weights, and regularizes the edit to prevent it.

- **[Edit at your own risk: evaluating the robustness of edited models to distribution shifts](https://arxiv.org/abs/2303.00046)** [![arXiv](https://img.shields.io/badge/arXiv-2303.00046-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2303.00046)<br>
  <sub>*Davis Brown et al.* · 2023-02-28 · 9 citations</sub><br>
  Studies how weight-edited models behave under distribution shift and finds that edits can quietly hurt robustness.

- **[Does Localization Inform Editing? Surprising Differences in Causality-Based Localization vs. Knowledge Editing in Language Models](https://arxiv.org/abs/2301.04213)** [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS_2023-blue?style=flat-square)](https://arxiv.org/abs/2301.04213) [![Code](https://img.shields.io/github/stars/google/belief-localization?style=flat-square&logo=github&label=Code)](https://github.com/google/belief-localization)<br>
  <sub>*Peter Hase et al.* · 2023-01-10 · 371 citations</sub><br>
  Finds that where causal tracing localizes a fact barely predicts which layer is best to edit, questioning localization as a guide to weight edits.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="task-vectors-task-arithmetic-and-model-merging"></a>
### Task Vectors, Task Arithmetic and Model Merging (58)

*Treating fine-tuning deltas as vectors to add, negate, and combine, and merging trained models directly in weight space.*

- **[BasisMerge: Continual Merging of Vision-Language-Action Policies with Protected Singular Subspaces](https://arxiv.org/abs/2612.47872)** [![arXiv](https://img.shields.io/badge/arXiv-2612.47872-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.47872)<br>
  <sub>*Weidong Wang et al.* · 2026-12-30 · 0 citations</sub><br>
  Merges robot policies one after another under a fixed rank budget, shielding the dominant singular directions of earlier updates so that new skills do not overwrite old ones.

- **[One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well](https://arxiv.org/abs/2612.46812)** [![arXiv](https://img.shields.io/badge/arXiv-2612.46812-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.46812)<br>
  <sub>*Jinghan Yu et al.* · 2026-12-29 · 0 citations</sub><br>
  Shows that rounding a merge to BF16 can flip many weights together near a 50/50 mix, because post-training often moves a weight by just one representable step, and offers stochastic rounding as a remedy.

- **[ModuleFit: Preserving Module Composition in Model Merge](https://arxiv.org/abs/2612.44671)** [![arXiv](https://img.shields.io/badge/arXiv-2612.44671-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.44671) [![Code](https://img.shields.io/github/stars/inclusionAI/Uni-merge?style=flat-square&logo=github&label=Code)](https://github.com/inclusionAI/Uni-merge)<br>
  <sub>*Ziheng Peng et al.* · 2026-12-28 · 0 citations</sub><br>
  Shows that merging projections independently breaks how modules work together in a layer, and fits merged weights at projection, component, and block level from a few unlabeled prompts.

- **[Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers](https://arxiv.org/abs/2612.43551)** [![AAAI 2027](https://img.shields.io/badge/AAAI_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.43551)<br>
  <sub>*Zikang Yu et al.* · 2026-12-27 · 1 citation</sub><br>
  Has an LLM write the merging programs themselves and evolves them alongside the source models, replacing fixed merge rules for neural routing solvers.

- **[Refusal Erosion Predicts Which Individually Safe LoRA Adapters Become Unsafe When Merged](https://arxiv.org/abs/2612.41533)** [![ISNN 2027](https://img.shields.io/badge/ISNN_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.41533)<br>
  <sub>*Orkhan Javadli et al.* · 2026-12-24 · 0 citations</sub><br>
  Predicts which harmless-looking adapters become unsafe once merged from a per-adapter score that adds up almost linearly, so a hub can be audited with fewer test merges.

- **[Dormant Traits: Distilled Image Generators Silently Inherit Their Teachers' Hidden Behaviour](https://arxiv.org/abs/2612.40267)** [![arXiv](https://img.shields.io/badge/arXiv-2612.40267-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.40267)<br>
  <sub>*Yixuan Luo et al.* · 2026-12-24 · 0 citations</sub><br>
  Uses scaled weight deltas as an audit tool, since amplifying a distilled generator's change from its base, or adding sibling adapters, exposes hidden teacher traits that normal samples never show.

- **[DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://arxiv.org/abs/2612.39741)** [![ICLR 2027](https://img.shields.io/badge/ICLR_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.39741) [![Code](https://img.shields.io/github/stars/bjzhb666/DESA?style=flat-square&logo=github&label=Code)](https://github.com/bjzhb666/DESA)<br>
  <sub>*Hongbo Zhao et al.* · 2026-12-23 · 0 citations</sub><br>
  Finds that task vectors from RL-trained experts differ sharply in energy, which skews spectral merging toward the loudest expert, and rebalances how much each one contributes.

- **[CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging](https://arxiv.org/abs/2612.38977)** [![arXiv](https://img.shields.io/badge/arXiv-2612.38977-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.38977) [![Code](https://img.shields.io/github/stars/inclusionAI/Uni-merge?style=flat-square&logo=github&label=Code)](https://github.com/inclusionAI/Uni-merge)<br>
  <sub>*Yan Hong et al.* · 2026-12-23 · 0 citations</sub><br>
  Uses a few prompt activations to decide where each specialist's weight delta matters and treats the base model as something to preserve, limiting drift when merging up to 16 experts.

- **[OTLA: Weighted Layer Alignment via Optimal Transport for Model Transfer Across Depths](https://arxiv.org/abs/2612.37670)** [![ICLR 2027](https://img.shields.io/badge/ICLR_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.37670) [![Code](https://img.shields.io/github/stars/lorenzo-27/otla-rebasin?style=flat-square&logo=github&label=Code)](https://github.com/lorenzo-27/otla-rebasin)<br>
  <sub>*Lorenzo Benedetti et al.* · 2026-12-22 · 0 citations</sub><br>
  Lets a task vector move between models of different depths by learning a soft layer matching with optimal transport, so weight-space edits are not tied to one architecture size.

- **[Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures](https://arxiv.org/abs/2612.34421)** [![arXiv](https://img.shields.io/badge/arXiv-2612.34421-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.34421)<br>
  <sub>*Bing Liu et al.* · 2026-12-21 · 0 citations</sub><br>
  Shows at 124B scale that late pre-training runs on different data mixtures can be averaged into a better base model instead of keeping only the best run.

- **[IF-Merge: Model Merging with Iterative Function-Space Feedback](https://arxiv.org/abs/2612.32898)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32898-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32898)<br>
  <sub>*Yifu Guo et al.* · 2026-12-20 · 0 citations</sub><br>
  Repeatedly refits a merged model to its experts' predictions with gradient-free layer solves, re-estimating activation statistics and curvature as the merge moves.

- **[From Collapse to Composition: Canonical Generators for Weight-Space Merging](https://arxiv.org/abs/2612.32113)** [![AAAI 2027](https://img.shields.io/badge/AAAI_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.32113)<br>
  <sub>*Sawan Kumar and Souvik Chakraborty* · 2026-12-19 · 0 citations</sub><br>
  Explains why averaging independently trained generators collapses diversity, and gives a parameterization in which averaging weights is exactly averaging functions.

- **[Gated Task Arithmetic: Controlling Task-Specific Input Information Flow in Model Merging](https://arxiv.org/abs/2612.30663)** [![arXiv](https://img.shields.io/badge/arXiv-2612.30663-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.30663)<br>
  <sub>*Seungho Lee et al.* · 2026-12-18 · 0 citations</sub><br>
  Controls which inputs each task vector responds to, using gates derived from the vector's own singular directions and folded into the merged weights, so interference drops without data or inference cost.

- **[Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging](https://arxiv.org/abs/2612.30467)** [![arXiv](https://img.shields.io/badge/arXiv-2612.30467-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.30467)<br>
  <sub>*Jinyu Tian* · 2026-12-18 · 0 citations</sub><br>
  Warns that a merge can beat both parents on aggregate scores while losing a third to a half of the facts only one parent knew, and traces the loss to dilution of singly stored knowledge.

- **[How Language Structure Shapes Cross-Lingual Model Merging](https://arxiv.org/abs/2612.27812)** [![arXiv](https://img.shields.io/badge/arXiv-2612.27812-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.27812)<br>
  <sub>*William Lane* · 2026-12-17 · 0 citations</sub><br>
  Maps where cross-lingual task-vector interference happens layer by layer across 30 languages and shows that language updates can silently dominate by norm, fixed by a per-matrix norm cap.

- **[Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking](https://arxiv.org/abs/2612.25108)** [![AAAI 2027](https://img.shields.io/badge/AAAI_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.25108) [![Code](https://img.shields.io/github/stars/starswithoutwords/sst-merge?style=flat-square&logo=github&label=Code)](https://github.com/starswithoutwords/sst-merge)<br>
  <sub>*Yuxin Wu and Hongteng Xu* · 2026-12-15 · 0 citations</sub><br>
  Keeps early task vectors recoverable when models are merged one at a time by tracking a shared low-rank subspace of the cumulative task vector and re-projecting each stored task component as it shifts (SST).

- **[Merging RL Experts: Skills Add, Drifts Compound](https://arxiv.org/abs/2612.24751)** [![arXiv](https://img.shields.io/badge/arXiv-2612.24751-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.24751)<br>
  <sub>*Fadhel Ayed et al.* · 2026-12-15 · 1 citation</sub><br>
  Finds that summed RL expert updates keep their skills but drift from the base model more than additively, and that resetting a few shared sensitive coordinates removes most of the drift.

- **[SkillVec: Extracting Composable Skills via Weight-Space Editing](https://arxiv.org/abs/2612.02295)** [![arXiv](https://img.shields.io/badge/arXiv-2612.02295-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.02295) [![Code](https://img.shields.io/github/stars/Rituraj003/SkillVec?style=flat-square&logo=github&label=Code)](https://github.com/Rituraj003/SkillVec)<br>
  <sub>*Rituraj Sharma et al.* · 2026-11-30 · 1 citation</sub><br>
  Exploits the asymmetric A/B structure of LoRA updates to strip input-direction sensitivity from independently trained adapters, yielding skill vectors that compose by plain addition with less interference than merging baselines.

- **[One Offset, Many Models: A Weight-Space Audit of Decision Models](https://arxiv.org/abs/2611.39674)** [![arXiv](https://img.shields.io/badge/arXiv-2611.39674-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.39674) [![Code](https://img.shields.io/github/stars/knoveleng/one-offset?style=flat-square&logo=github&label=Code)](https://github.com/knoveleng/one-offset)<br>
  <sub>*Quy-Anh Dang and Chris Ngo* · 2026-11-29 · 0 citations</sub><br>
  Splits 31 independently released fine-tunes into a constant per-matrix offset plus an input-dependent remainder, finding the offsets align across groups and that their average, added to an untouched base, gives most of the gain with no training.

- **[The Marauder's Map: Bézier Manifolds Reveal Hidden Surfaces for Model Merging and Ensembling](https://arxiv.org/abs/2611.33353)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2611.33353) [![Code](https://img.shields.io/github/stars/abhi-iyer/nimbus?style=flat-square&logo=github&label=Code)](https://github.com/abhi-iyer/nimbus)<br>
  <sub>*Abhiram Iyer et al.* · 2026-11-24 · 0 citations</sub><br>
  Extends mode connectivity from paths and sheets to a learned high-dimensional Bézier manifold linking many independently trained specialists, a weight-space region of multi-task solutions.

- **[Interference Bounds and Merge-Aware Training Dynamics for Composable Fine-Tuned Models](https://arxiv.org/abs/2611.25430)** [![arXiv](https://img.shields.io/badge/arXiv-2611.25430-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25430)<br>
  <sub>*Alireza Moayedikia* · 2026-11-19 · 0 citations</sub><br>
  Gives a curvature-based interference bound that predicts when task vectors compose, plus a fine-tuning regularizer that keeps updates mergeable.

- **[Watch Where You Linearize: Predicting and Correcting Model-Merging Interference](https://arxiv.org/abs/2611.25000)** [![arXiv](https://img.shields.io/badge/arXiv-2611.25000-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.25000)<br>
  <sub>*Ido Nitzan Hidekel and Dan Raviv* · 2026-11-18 · 1 citation</sub><br>
  Shows that a directional derivative along another task's vector predicts merging interference before the merge is built, provided it is evaluated at the right point in weight space.

- **[Platonic Task Arithmetic](https://arxiv.org/abs/2610.00929)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2610.00929) [![Code](https://img.shields.io/github/stars/jhpark-ai/Platonic-Task-Arithmetic?style=flat-square&logo=github&label=Code)](https://github.com/jhpark-ai/Platonic-Task-Arithmetic)<br>
  <sub>*Junghwan Park and Woojin Cho* · 2026-10-01 · 0 citations</sub><br>
  Proposes architecture-agnostic task descriptors so task arithmetic works across different models.

- **[When Do Task Vectors Interfere? Mapping the Validity Boundaries of Weight-Space Composition](https://arxiv.org/abs/2608.09490)** [![arXiv](https://img.shields.io/badge/arXiv-2608.09490-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.09490)<br>
  <sub>*Chencheng Zhu et al.* · 2026-08-10 · 3 citations</sub><br>
  Pre-registered study showing that task-vector interference is real but depends on the input and prompt.

- **[Scaling Linear Mode Connectivity and Merging to Billion Parameter Pretrained Transformers](https://arxiv.org/abs/2606.23607)** [![arXiv](https://img.shields.io/badge/arXiv-2606.23607-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.23607) [![Code](https://img.shields.io/github/stars/VILA-Lab/Dual-Learned-Matching?style=flat-square&logo=github&label=Code)](https://github.com/VILA-Lab/Dual-Learned-Matching)<br>
  <sub>*Tianyi Li and Zhiqiang Shen* · 2026-06-22 · 3 citations</sub><br>
  Uses function-preserving weight transformations to reach linear mode connectivity and merging for billion-parameter transformers.

- **[RogueMerge: Robust and Unified Attacks against LLM Model Merging](https://arxiv.org/abs/2606.03344)** [![IEEE S&P 2027](https://img.shields.io/badge/IEEE_S%26P_2027-blue?style=flat-square)](https://arxiv.org/abs/2606.03344) [![Code](https://img.shields.io/github/stars/jzhang538/RogueMerge?style=flat-square&logo=github&label=Code)](https://github.com/jzhang538/RogueMerge)<br>
  <sub>*Jinghuai Zhang et al.* · 2026-06-02 · 1 citation</sub><br>
  Shows that malicious task vectors can attack merged LLMs, a supply-chain risk of weight-space composition.

- **[Understanding and Enforcing Weight Disentanglement in Task Arithmetic](https://arxiv.org/abs/2604.17078)** [![CVPR 2026](https://img.shields.io/badge/CVPR_2026-blue?style=flat-square)](https://arxiv.org/abs/2604.17078) [![Code](https://img.shields.io/github/stars/RL-MIND/OrthoReg?style=flat-square&logo=github&label=Code)](https://github.com/RL-MIND/OrthoReg)<br>
  <sub>*Shangge Liu et al.* · 2026-04-18 · 7 citations</sub><br>
  Explains weight disentanglement and task-vector orthogonality through task-feature specialization, and enforces it.

- **[Dataless Weight Disentanglement in Task Arithmetic via Kronecker-Factored Approximate Curvature](https://arxiv.org/abs/2602.17385)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.17385) [![Code](https://img.shields.io/github/stars/aimagelab/mammoth?style=flat-square&logo=github&label=Code)](https://github.com/aimagelab/mammoth)<br>
  <sub>*Angelo Porrello et al.* · 2026-02-19 · 11 citations</sub><br>
  Disentangles task vectors with a K-FAC curvature regularizer that needs no task data.

- **[Transporting Task Vectors across Different Architectures without Training](https://arxiv.org/abs/2602.12952)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.12952) [![Code](https://img.shields.io/github/stars/apanariello4/merge-and-rebase?style=flat-square&logo=github&label=Code)](https://github.com/apanariello4/merge-and-rebase)<br>
  <sub>*Filippo Rinaldi et al.* · 2026-02-13 · 8 citations</sub><br>
  Transfers task updates in closed form across models of different width and architecture (Theseus).

- **[The Appeal and Reality of Recycling LoRAs with Adaptive Merging](https://arxiv.org/abs/2602.12323)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.12323) [![Code](https://img.shields.io/github/stars/r-three/realistic-adaptive-merging?style=flat-square&logo=github&label=Code)](https://github.com/r-three/realistic-adaptive-merging)<br>
  <sub>*Haokun Liu et al.* · 2026-02-12 · 10 citations</sub><br>
  Tests adaptive LoRA merging on about a thousand real Hugging Face adapters and finds the practical gains much smaller than claimed.

- **[Symmetry-Aware Graph Metanetwork Autoencoders: Model Merging through Parameter Canonicalization](https://arxiv.org/abs/2511.12601)** [![arXiv](https://img.shields.io/badge/arXiv-2511.12601-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2511.12601) [![Code](https://img.shields.io/github/stars/odyboufalaki/Symmetry-Aware-Graph-Metanetwork-Autoencoders?style=flat-square&logo=github&label=Code)](https://github.com/odyboufalaki/Symmetry-Aware-Graph-Metanetwork-Autoencoders)<br>
  <sub>*Odysseas Boufalis et al.* · 2025-11-16 · 0 citations</sub><br>
  Canonicalizes permutation and scaling symmetries with a metanetwork autoencoder so that independently trained models can be merged.

- **[Model Merging with Functional Dual Anchors](https://arxiv.org/abs/2510.21223)** [![arXiv](https://img.shields.io/badge/arXiv-2510.21223-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.21223)<br>
  <sub>*Kexuan Shi et al.* · 2025-10-24 · 6 citations</sub><br>
  Constructs synthetic inputs whose gradients match task vectors, connecting parameter-space and input-space merging.

- **[Do We Really Need Permutations? Impact of Model Width on Linear Mode Connectivity](https://arxiv.org/abs/2510.08023)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.08023)<br>
  <sub>*Akira Ito et al.* · 2025-10-09 · 6 citations</sub><br>
  Revisits whether permutation alignment is needed for linear mode connectivity, highlighting the role of width.

- **[Gradient-Sign Masking for Task Vector Transport Across Pre-Trained Models](https://arxiv.org/abs/2510.09658)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.09658) [![Code](https://img.shields.io/github/stars/fillo-rinaldi/GradFix?style=flat-square&logo=github&label=Code)](https://github.com/fillo-rinaldi/GradFix)<br>
  <sub>*Filippo Rinaldi et al.* · 2025-10-07 · 6 citations</sub><br>
  Transports a task vector to a newer release of the base model with gradient-sign masking (GradFix).

- **[How does the optimizer implicitly bias the model merging loss landscape?](https://arxiv.org/abs/2510.04686)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.04686)<br>
  <sub>*Chenxiang Zhang et al.* · 2025-10-06 · 3 citations</sub><br>
  Shows that the effective noise scale of the optimizer shapes how mergeable the resulting weights are.

- **[Model Merging Scaling Laws in Large Language Models](https://arxiv.org/abs/2509.24244)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2509.24244) [![Code](https://img.shields.io/github/stars/InfiXAI/Merging-Scaling-Law?style=flat-square&logo=github&label=Code)](https://github.com/InfiXAI/Merging-Scaling-Law)<br>
  <sub>*Yuanyi Wang et al.* · 2025-09-29 · 21 citations</sub><br>
  Finds power-law scaling of merging gains with model size and number of merged experts.

- **[Null-Space Filtering for Data-Free Continual Model Merging: Preserving Stability, Promoting Plasticity](https://arxiv.org/abs/2509.21413)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2509.21413) [![Code](https://img.shields.io/github/stars/zihuanqiu/NUFILT?style=flat-square&logo=github&label=Code)](https://github.com/zihuanqiu/NUFILT)<br>
  <sub>*Zihuan Qiu et al.* · 2025-09-25 · 11 citations</sub><br>
  Shows that task vectors align with representation subspaces and uses null-space filtering for data-free continual merging.

- **[Generalized Linear Mode Connectivity for Transformers](https://arxiv.org/abs/2506.22712)** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.22712) [![Code](https://img.shields.io/github/stars/alexandertheus/Generalized-LMC-for-Transformers?style=flat-square&logo=github&label=Code)](https://github.com/alexandertheus/Generalized-LMC-for-Transformers)<br>
  <sub>*Alexander Theus et al.* · 2025-06-28 · 28 citations</sub><br>
  Unifies permutation, orthogonal, and invertible symmetries to obtain linear mode connectivity and merging for transformers.

- **[Model Merging in Pre-training of Large Language Models](https://arxiv.org/abs/2505.12082)** [![arXiv](https://img.shields.io/badge/arXiv-2505.12082-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.12082)<br>
  <sub>*Yunshui Li et al.* · 2025-05-17 · 48 citations</sub><br>
  Merges checkpoints during LLM pre-training and shows that the merges predict the gains of learning-rate annealing.

- **[No Task Left Behind: Isotropic Model Merging with Common and Task-Specific Subspaces](https://arxiv.org/abs/2502.04959)** [![ICML 2025](https://img.shields.io/badge/ICML_2025-blue?style=flat-square)](https://arxiv.org/abs/2502.04959) [![Code](https://img.shields.io/github/stars/danielm1405/iso-merging?style=flat-square&logo=github&label=Code)](https://github.com/danielm1405/iso-merging)<br>
  <sub>*Daniel Marczak et al.* · 2025-02-07 · 170 citations</sub><br>
  Merges by flattening the singular-value spectrum of the summed task matrix, with separate common and task-specific subspaces (Iso-C, Iso-CTS).

- **[Task Singular Vectors: Reducing Task Interference in Model Merging](https://arxiv.org/abs/2412.00081)** [![CVPR 2025](https://img.shields.io/badge/CVPR_2025-blue?style=flat-square)](https://arxiv.org/abs/2412.00081) [![Code](https://img.shields.io/github/stars/AntoAndGar/task_singular_vectors?style=flat-square&logo=github&label=Code)](https://github.com/AntoAndGar/task_singular_vectors)<br>
  <sub>*Antonio Andrea Gargiulo et al.* · 2024-11-26 · 249 citations</sub><br>
  Analyses task vectors layer by layer through their singular vectors, which enables compression and interference-aware merging (TSV-Merge).

- **[Model merging with SVD to tie the Knots](https://arxiv.org/abs/2410.19735)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2410.19735) [![Code](https://img.shields.io/github/stars/gstoica27/KnOTS?style=flat-square&logo=github&label=Code)](https://github.com/gstoica27/KnOTS)<br>
  <sub>*George Stoica et al.* · 2024-10-25 · 208 citations</sub><br>
  Aligns LoRA updates in a shared SVD basis before merging so that existing merging methods work on LoRA models (KnOTS).

- **[What Matters for Model Merging at Scale?](https://arxiv.org/abs/2410.03617)** [![arXiv](https://img.shields.io/badge/arXiv-2410.03617-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.03617)<br>
  <sub>*Prateek Yadav et al.* · 2024-10-04 · 85 citations</sub><br>
  Systematic study of merging LLMs up to 64B parameters, showing how base-model quality and size change what works.

- **[Localizing Task Information for Improved Model Merging and Compression](https://arxiv.org/abs/2405.07813)** [![ICML 2024](https://img.shields.io/badge/ICML_2024-blue?style=flat-square)](https://arxiv.org/abs/2405.07813) [![Code](https://img.shields.io/github/stars/nik-dim/tall_masks?style=flat-square&logo=github&label=Code)](https://github.com/nik-dim/tall_masks)<br>
  <sub>*Ke Wang et al.* · 2024-05-13 · 182 citations</sub><br>
  Shows that task information survives merging and can be localized in weights with binary masks, enabling near-lossless recovery (TALL masks).

- **[Evolutionary Optimization of Model Merging Recipes](https://arxiv.org/abs/2403.13187)** [![Nature Machine Intelligence 2025](https://img.shields.io/badge/Nature_Machine_Intelligence_2025-blue?style=flat-square)](https://arxiv.org/abs/2403.13187) [![Code](https://img.shields.io/github/stars/SakanaAI/evolutionary-model-merge?style=flat-square&logo=github&label=Code)](https://github.com/SakanaAI/evolutionary-model-merge)<br>
  <sub>*Takuya Akiba et al.* · 2024-03-19 · 308 citations</sub><br>
  Uses evolutionary search over parameter-space and layer-routing merge recipes to build new models automatically.

- **[Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](https://arxiv.org/abs/2311.03099)** [![ICML 2024](https://img.shields.io/badge/ICML_2024-blue?style=flat-square)](https://arxiv.org/abs/2311.03099) [![Code](https://img.shields.io/github/stars/yule-BUAA/MergeLM?style=flat-square&logo=github&label=Code)](https://github.com/yule-BUAA/MergeLM)<br>
  <sub>*Le Yu et al.* · 2023-11-06 · 1,045 citations</sub><br>
  Shows that most fine-tuning delta parameters can be randomly dropped and the rest rescaled, which makes merging LLM deltas easy (DARE).

- **[Transformer Fusion with Optimal Transport](https://arxiv.org/abs/2310.05719)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2310.05719) [![Code](https://img.shields.io/github/stars/graldij/transformer-fusion?style=flat-square&logo=github&label=Code)](https://github.com/graldij/transformer-fusion)<br>
  <sub>*Moritz Imfeld et al.* · 2023-10-09 · 51 citations</sub><br>
  Fuses transformers with soft optimal-transport alignment of their components, including models of different widths.

- **[Chat Vector: A Simple Approach to Equip LLMs with Instruction Following and Model Alignment in New Languages](https://arxiv.org/abs/2310.04799)** [![ACL 2024](https://img.shields.io/badge/ACL_2024-blue?style=flat-square)](https://arxiv.org/abs/2310.04799) [![Code](https://img.shields.io/github/stars/aqweteddy/ChatVector?style=flat-square&logo=github&label=Code)](https://github.com/aqweteddy/ChatVector)<br>
  <sub>*Shih-Cheng Huang et al.* · 2023-10-07 · 78 citations</sub><br>
  Adds the weight difference between a chat model and its base to a model continually pre-trained in a new language, transplanting instruction following (Chat Vector).

- **[AdaMerging: Adaptive Model Merging for Multi-Task Learning](https://arxiv.org/abs/2310.02575)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2310.02575) [![Code](https://img.shields.io/github/stars/EnnengYang/AdaMerging?style=flat-square&logo=github&label=Code)](https://github.com/EnnengYang/AdaMerging)<br>
  <sub>*Enneng Yang et al.* · 2023-10-04 · 369 citations</sub><br>
  Learns task-wise and layer-wise merging coefficients without labels by minimizing prediction entropy (AdaMerging).

- **[LoraHub: Efficient Cross-Task Generalization via Dynamic LoRA Composition](https://arxiv.org/abs/2307.13269)** [![COLM 2024](https://img.shields.io/badge/COLM_2024-blue?style=flat-square)](https://arxiv.org/abs/2307.13269) [![Code](https://img.shields.io/github/stars/sail-sg/lorahub?style=flat-square&logo=github&label=Code)](https://github.com/sail-sg/lorahub)<br>
  <sub>*Chengsong Huang et al.* · 2023-07-25 · 512 citations</sub><br>
  Composes many LoRA modules for a new task with a few examples and gradient-free search over the combination weights (LoraHub).

- **[TIES-Merging: Resolving Interference When Merging Models](https://arxiv.org/abs/2306.01708)** [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS_2023-blue?style=flat-square)](https://arxiv.org/abs/2306.01708) [![Code](https://img.shields.io/github/stars/prateeky2806/ties-merging?style=flat-square&logo=github&label=Code)](https://github.com/prateeky2806/ties-merging)<br>
  <sub>*Prateek Yadav et al.* · 2023-06-02 · 1,309 citations</sub><br>
  Resolves interference between task vectors by trimming small deltas and electing a sign per parameter before merging (TIES-Merging).

- **[Task Arithmetic in the Tangent Space: Improved Editing of Pre-Trained Models](https://arxiv.org/abs/2305.12827)** [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.12827) [![Code](https://img.shields.io/github/stars/gortizji/tangent_task_arithmetic?style=flat-square&logo=github&label=Code)](https://github.com/gortizji/tangent_task_arithmetic)<br>
  <sub>*Guillermo Ortiz-Jimenez et al.* · 2023-05-22 · 325 citations</sub><br>
  Explains task arithmetic through weight disentanglement and shows that fine-tuning in the tangent space makes task vectors compose better.

- **[ZipIt! Merging Models from Different Tasks without Training](https://arxiv.org/abs/2305.03053)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2305.03053) [![Code](https://img.shields.io/github/stars/gstoica27/ZipIt?style=flat-square&logo=github&label=Code)](https://github.com/gstoica27/ZipIt)<br>
  <sub>*George Stoica et al.* · 2023-05-04 · 240 citations</sub><br>
  Merges differently initialized models trained on different tasks by zipping redundant features within and across models (ZipIt!).

- **[Dataless Knowledge Fusion by Merging Weights of Language Models](https://arxiv.org/abs/2212.09849)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2212.09849) [![Code](https://img.shields.io/github/stars/bloomberg/dataless-model-merging?style=flat-square&logo=github&label=Code)](https://github.com/bloomberg/dataless-model-merging)<br>
  <sub>*Xisen Jin et al.* · 2022-12-19 · 518 citations</sub><br>
  Merges linear layers in closed form by solving a regression on stored activation statistics, with no training data (RegMean).

- **[Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2212.04089) [![Code](https://img.shields.io/github/stars/mlfoundations/task_vectors?style=flat-square&logo=github&label=Code)](https://github.com/mlfoundations/task_vectors)<br>
  <sub>*Gabriel Ilharco et al.* · 2022-12-08 · 1,656 citations</sub><br>
  Introduces task vectors, the weight difference from fine-tuning, and shows that adding, negating, and combining them edits model behaviour.

- **[Git Re-Basin: Merging Models modulo Permutation Symmetries](https://arxiv.org/abs/2209.04836)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2209.04836) [![Code](https://img.shields.io/github/stars/samuela/git-re-basin?style=flat-square&logo=github&label=Code)](https://github.com/samuela/git-re-basin)<br>
  <sub>*Samuel K. Ainsworth et al.* · 2022-09-11 · 682 citations</sub><br>
  Permutes one network's neurons to match another's so independently trained models land in one basin and can be merged (Git Re-Basin).

- **[Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](https://arxiv.org/abs/2203.05482)** [![ICML 2022](https://img.shields.io/badge/ICML_2022-blue?style=flat-square)](https://arxiv.org/abs/2203.05482) [![Code](https://img.shields.io/github/stars/mlfoundations/model-soups?style=flat-square&logo=github&label=Code)](https://github.com/mlfoundations/model-soups)<br>
  <sub>*Mitchell Wortsman et al.* · 2022-03-10 · 2,181 citations</sub><br>
  Shows that averaging the weights of several fine-tuned models beats selecting the best one, establishing weight-space ensembling (model soups).

- **[Merging Models with Fisher-Weighted Averaging](https://arxiv.org/abs/2111.09832)** [![NeurIPS 2022](https://img.shields.io/badge/NeurIPS_2022-blue?style=flat-square)](https://arxiv.org/abs/2111.09832) [![Code](https://img.shields.io/github/stars/mmatena/model_merging?style=flat-square&logo=github&label=Code)](https://github.com/mmatena/model_merging)<br>
  <sub>*Michael Matena and Colin Raffel* · 2021-11-18 · 860 citations</sub><br>
  Frames merging as combining posteriors and weights each parameter by its Fisher information when averaging models.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="weight-space-learning"></a>
### Weight-Space Learning (45)

*Networks that take other networks' weights as input, including equivariant metanetworks, neural functionals, and weight embeddings.*

- **[Weight-Space 3D Object Localization on Real-World NeRFs](https://arxiv.org/abs/2612.49149)** [![arXiv](https://img.shields.io/badge/arXiv-2612.49149-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.49149)<br>
  <sub>*Azeez Abdikarim et al.* · 2026-12-30 · 0 citations</sub><br>
  Scales weight-space learning to real scenes by predicting 3D boxes straight from the fitted parameters of thousands of NeRFs, far faster than rendering views, though with looser boxes.

- **[What Does the Latent Space of a Weight-Space Foundation Model Support?](https://arxiv.org/abs/2612.32780)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32780-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32780)<br>
  <sub>*Quan Mai* · 2026-12-20 · 0 citations</sub><br>
  Independent audit of the Theta weight autoencoder: its latent space mirrors raw weight geometry, ignores permutation symmetry, and rarely makes merging or auditing easier than working on the weights themselves.

- **[Weights Aren not Enough: Weight-Space LoRA Backdoor Detection Measures Training Distribution, Not Backdoors](https://arxiv.org/abs/2612.28778)** [![arXiv](https://img.shields.io/badge/arXiv-2612.28778-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.28778)<br>
  <sub>*Srivathsa H. Honyal et al.* · 2026-12-17 · 1 citation</sub><br>
  Audits a perfect-scoring weight-space LoRA backdoor detector by checking which adapters actually carry working backdoors, showing it mostly flags training intensity and can be evaded by spreading or data-matching the update.

- **[Theta: A Foundation Model of Neural Networks](https://arxiv.org/abs/2612.25075)** [![arXiv](https://img.shields.io/badge/arXiv-2612.25075-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.25075) [![Code](https://img.shields.io/github/stars/weightspacelabs/theta?style=flat-square&logo=github&label=Code)](https://github.com/weightspacelabs/theta)<br>
  <sub>*Boris Knyazev et al.* · 2026-12-15 · 5 citations</sub><br>
  Scales weight-space autoencoding to 3B parameters and 50,000 open-weight models, giving one latent space in which arbitrary networks can be embedded, reconstructed and optimized.

- **[LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation](https://arxiv.org/abs/2612.14821)** [![arXiv](https://img.shields.io/badge/arXiv-2612.14821-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.14821)<br>
  <sub>*Yuanhe Guo et al.* · 2026-12-09 · 0 citations</sub><br>
  Characterizes diffusion LoRAs by the semantic change they cause and aligns raw LoRA weights with CLIP space, so adapters can be searched by text or image directly from their weights.

- **[Hierarchical Graph Metanetworks](https://arxiv.org/abs/2611.34726)** [![arXiv](https://img.shields.io/badge/arXiv-2611.34726-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34726)<br>
  <sub>*Ioannis Kalogeropoulos et al.* · 2026-11-25 · 0 citations</sub><br>
  Pools graph metanetworks along the layer and block hierarchy of the input network, keeping permutation symmetry, so learning on weights scales to ResNet and ViT zoos of up to 86M parameters.

- **[The Reference Matters: Displacement Probing for Weight-Space Learning](https://arxiv.org/abs/2611.33998)** [![arXiv](https://img.shields.io/badge/arXiv-2611.33998-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.33998) [![Code](https://img.shields.io/github/stars/hoonki2002/DSProbe?style=flat-square&logo=github&label=Code)](https://github.com/hoonki2002/DSProbe)<br>
  <sub>*Haechan Shin et al.* · 2026-11-25 · 0 citations</sub><br>
  Shows that probing models fine-tuned from a shared origin works because of their displacement from that origin, and probes the displacement directly for a stronger, cheaper weight-space learner.

- **[Learning to Compare Neural Representations from Parameterized Computation Graphs](https://arxiv.org/abs/2611.26081)** [![arXiv](https://img.shields.io/badge/arXiv-2611.26081-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.26081)<br>
  <sub>*Ya-Wei Eileen Lin et al.* · 2026-11-19 · 0 citations</sub><br>
  A graph metanetwork that predicts cross-model representation similarity from parameters alone, so layers can be matched or stitched without running data through the models.

- **[Adapters as Data: The Latent Space of LoRAs](https://arxiv.org/abs/2611.07775)** [![NeurIPS 2026 Workshop](https://img.shields.io/badge/NeurIPS_2026_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2611.07775) [![Code](https://img.shields.io/github/stars/HSG-AIML/Adapters_as_Data?style=flat-square&logo=github&label=Code)](https://github.com/HSG-AIML/Adapters_as_Data)<br>
  <sub>*Moritz Grävinghoff et al.* · 2026-11-05 · 0 citations</sub><br>
  Learns a latent space over populations of LoRA adapters that supports sampling, editing, and inverting adapters.

- **[Interfaces and Modules: A Scalable Representation for Weight-Space Learning across Architectures](https://arxiv.org/abs/2610.21995)** [![arXiv](https://img.shields.io/badge/arXiv-2610.21995-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.21995)<br>
  <sub>*Michał Kozyra and Michael Bronstein* · 2026-10-15 · 1 citation</sub><br>
  Compiles arbitrary PyTorch models into typed symmetry graphs, giving one scalable weight encoder across architectures.

- **[Graph Metanetworks for Transformer Based Language Models](https://arxiv.org/abs/2610.18471)** [![arXiv](https://img.shields.io/badge/arXiv-2610.18471-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.18471)<br>
  <sub>*Yonathan Wolanowsky et al.* · 2026-10-13 · 1 citation</sub><br>
  A graph metanetwork that respects the full symmetry group of transformer language-model weights, including attention-head symmetries.

- **[Who Built This Model? Tracing LLM Lineage via Spectral Fingerprints in Weight Space](https://arxiv.org/abs/2608.07786)** [![COLM 2026](https://img.shields.io/badge/COLM_2026-blue?style=flat-square)](https://arxiv.org/abs/2608.07786) [![Code](https://img.shields.io/github/stars/OPTML-Group/LLM-Biometrics?style=flat-square&logo=github&label=Code)](https://github.com/OPTML-Group/LLM-Biometrics)<br>
  <sub>*Yiwei Chen et al.* · 2026-08-07 · 3 citations</sub><br>
  Determines LLM lineage (independent, same series, or shared base) from spectral fingerprints of the weights alone.

- **[WeightCLIP: Aligning Datasets and Models for Weight Space Learning](https://arxiv.org/abs/2607.03551)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2607.03551) [![Code](https://img.shields.io/github/stars/HSG-AIML/WeightCLIP?style=flat-square&logo=github&label=Code)](https://github.com/HSG-AIML/WeightCLIP)<br>
  <sub>*Aron Asefaw et al.* · 2026-07-03 · 5 citations</sub><br>
  Learns a contrastive space shared by datasets and model weights, enabling retrieval of models for a dataset and the reverse.

- **[WARP: Weight-Space Analysis for Recovering Training Data Portfolios](https://arxiv.org/abs/2607.01686)** [![ICML 2026 Workshop](https://img.shields.io/badge/ICML_2026_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2607.01686) [![Code](https://img.shields.io/github/stars/SprocketLab/WARP?style=flat-square&logo=github&label=Code)](https://github.com/SprocketLab/WARP)<br>
  <sub>*Tzu-Heng Huang et al.* · 2026-07-02 · 1 citation</sub><br>
  Infers the mixture of fine-tuning data a released model was trained on from its weights.

- **[What Linear Probes Miss: Multi-View Probing for Weight-Space Learning](https://arxiv.org/abs/2605.23410)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2605.23410) [![Code](https://img.shields.io/github/stars/AI-hew-math/MVProbe?style=flat-square&logo=github&label=Code)](https://github.com/AI-hew-math/MVProbe)<br>
  <sub>*Eunwoo Heo et al.* · 2026-05-22 · 2 citations</sub><br>
  Extends probe-based weight-space learning with multi-view higher-order probing for analysing heterogeneous checkpoint collections.

- **[Quasi-Equivariant Metanetworks](https://arxiv.org/abs/2604.23720)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2604.23720)<br>
  <sub>*Viet-Hoang Tran et al.* · 2026-04-26 · 1 citation</sub><br>
  Relaxes strict equivariance in metanetworks toward the true functional symmetries of parameters.

- **[W2T: LoRA Weights Already Know What They Can Do](https://arxiv.org/abs/2603.15990)** [![arXiv](https://img.shields.io/badge/arXiv-2603.15990-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.15990) [![Code](https://img.shields.io/github/stars/xiaolonghan2000/Weight2Token?style=flat-square&logo=github&label=Code)](https://github.com/xiaolonghan2000/Weight2Token)<br>
  <sub>*Xiaolong Han et al.* · 2026-03-16 · 9 citations</sub><br>
  Puts LoRA updates in a canonical form and predicts an adapter's behaviour and performance directly from its weights.

- **[Weight space Detection of Backdoors in LoRA Adapters](https://arxiv.org/abs/2602.15195)** [![arXiv](https://img.shields.io/badge/arXiv-2602.15195-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.15195)<br>
  <sub>*David Puertolas Merenciano et al.* · 2026-02-16 · 0 citations</sub><br>
  Screens LoRA adapters for backdoors from spectral features of their weights, with no data and no knowledge of the trigger.

- **[On the Expressive Power of Permutation-Equivariant Weight-Space Networks](https://arxiv.org/abs/2602.01083)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2602.01083) [![Code](https://img.shields.io/github/stars/dayanadir/capacity_increase_inr_editing_experiment?style=flat-square&logo=github&label=Code)](https://github.com/dayanadir/capacity_increase_inr_editing_experiment)<br>
  <sub>*Adir Dayan et al.* · 2026-02-01 · 7 citations</sub><br>
  A systematic theory of what permutation-equivariant weight-space networks can and cannot express.

- **[Metanetworks as Regulatory Operators: Learning to Edit for Requirement Compliance](https://arxiv.org/abs/2512.15469)** [![arXiv](https://img.shields.io/badge/arXiv-2512.15469-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.15469)<br>
  <sub>*Ioannis Kalogeropoulos et al.* · 2025-12-17 · 1 citation</sub><br>
  Trains metanetworks that act as operators editing other networks' weights to meet requirements such as fairness or sparsity.

- **[Weight Space Representation Learning via Neural Field Adaptation](https://arxiv.org/abs/2512.01759)** [![CVPR 2026](https://img.shields.io/badge/CVPR_2026-blue?style=flat-square)](https://arxiv.org/abs/2512.01759)<br>
  <sub>*Zhuoqian Yang et al.* · 2025-12-01 · 2 citations</sub><br>
  Shows that anchoring neural fields to a shared pretrained base and fitting multiplicative LoRA makes their weights semantically structured, so the weights themselves work as representations for analysis and latent diffusion generation.

- **[Symmetry-Aware Fully-Amortized Optimization with Scale Equivariant Graph Metanetworks](https://arxiv.org/abs/2510.08300)** [![arXiv](https://img.shields.io/badge/arXiv-2510.08300-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.08300) [![Code](https://img.shields.io/github/stars/daniuyter/scalegmn_amortization?style=flat-square&logo=github&label=Code)](https://github.com/daniuyter/scalegmn_amortization)<br>
  <sub>*Bart Kuipers et al.* · 2025-10-09 · 0 citations</sub><br>
  Uses symmetry-aware metanetworks to amortize optimization, mapping a network's weights to fine-tuned weights in one shot.

- **[Can this Model Also Recognize Dogs? Zero-Shot Model Search from Weights](https://arxiv.org/abs/2502.09619)** [![arXiv](https://img.shields.io/badge/arXiv-2502.09619-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2502.09619)<br>
  <sub>*Jonathan Kahana et al.* · 2025-02-13 · 5 citations</sub><br>
  Searches model repositories by querying weights directly, for example for models that can recognize a given concept.

- **[Learning on Model Weights using Tree Experts](https://arxiv.org/abs/2410.13569)** [![CVPR 2025](https://img.shields.io/badge/CVPR_2025-blue?style=flat-square)](https://arxiv.org/abs/2410.13569) [![Code](https://img.shields.io/github/stars/eliahuhorwitz/ProbeX?style=flat-square&logo=github&label=Code)](https://github.com/eliahuhorwitz/ProbeX)<br>
  <sub>*Eliahu Horwitz et al.* · 2024-10-17 · 15 citations</sub><br>
  Learns weight representations with per-model-tree experts (ProbeX), aligning weights with text to enable zero-shot model classification and retrieval.

- **[Deep Linear Probe Generators for Weight Space Learning](https://arxiv.org/abs/2410.10811)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2410.10811) [![Code](https://img.shields.io/github/stars/jonkahana/ProbeGen?style=flat-square&logo=github&label=Code)](https://github.com/jonkahana/ProbeGen)<br>
  <sub>*Jonathan Kahana et al.* · 2024-10-14 · 24 citations</sub><br>
  Learns probe inputs that are passed through a network to read its function, a strong simple baseline for weight-space tasks.

- **[Learning on LoRAs: GL-Equivariant Processing of Low-Rank Weight Spaces for Large Finetuned Models](https://arxiv.org/abs/2410.04207)** [![arXiv](https://img.shields.io/badge/arXiv-2410.04207-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.04207)<br>
  <sub>*Theo Putterman et al.* · 2024-10-05 · 30 citations</sub><br>
  Designs GL-equivariant metanetworks that take LoRA factors as input, so populations of fine-tuned models can be learned on directly.

- **[Monomial Matrix Group Equivariant Neural Functional Networks](https://arxiv.org/abs/2409.11697)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2409.11697) [![Code](https://img.shields.io/github/stars/MathematicalAI-NUS/Monomial-NFN?style=flat-square&logo=github&label=Code)](https://github.com/MathematicalAI-NUS/Monomial-NFN)<br>
  <sub>*Viet-Hoang Tran et al.* · 2024-09-18 · 22 citations</sub><br>
  Builds metanetworks equivariant to the full monomial-matrix symmetry group (permutations plus scaling and sign flips), with far fewer parameters.

- **[Scale Equivariant Graph Metanetworks](https://arxiv.org/abs/2406.10685)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2406.10685) [![Code](https://img.shields.io/github/stars/jkalogero/scalegmn?style=flat-square&logo=github&label=Code)](https://github.com/jkalogero/scalegmn)<br>
  <sub>*Ioannis Kalogeropoulos et al.* · 2024-06-15 · 30 citations</sub><br>
  Extends graph metanetworks to be equivariant to scaling symmetries as well as permutations (ScaleGMN).

- **[Towards Scalable and Versatile Weight Space Learning](https://arxiv.org/abs/2406.09997)** [![ICML 2024](https://img.shields.io/badge/ICML_2024-blue?style=flat-square)](https://arxiv.org/abs/2406.09997) [![Code](https://img.shields.io/github/stars/HSG-AIML/SANE?style=flat-square&logo=github&label=Code)](https://github.com/HSG-AIML/SANE)<br>
  <sub>*Konstantin Schürholt et al.* · 2024-06-14 · 76 citations</sub><br>
  Scales weight-space representation learning to large models by processing weights as sequences of tokens, for both analysis and generation (SANE).

- **[Interpreting the Weight Space of Customized Diffusion Models](https://arxiv.org/abs/2406.09413)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2406.09413) [![Code](https://img.shields.io/github/stars/snap-research/weights2weights?style=flat-square&logo=github&label=Code)](https://github.com/snap-research/weights2weights)<br>
  <sub>*Amil Dravid et al.* · 2024-06-13 · 49 citations</sub><br>
  Models the space of personalized diffusion model weights as a linear subspace that can be sampled, edited along semantic directions, and inverted (weights2weights).

- **[The Empirical Impact of Neural Parameter Symmetries, or Lack Thereof](https://arxiv.org/abs/2405.20231)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2405.20231) [![Code](https://img.shields.io/github/stars/cptq/asymmetric-networks?style=flat-square&logo=github&label=Code)](https://github.com/cptq/asymmetric-networks)<br>
  <sub>*Derek Lim et al.* · 2024-05-30 · 29 citations</sub><br>
  Trains networks with parameter symmetries removed to measure empirically how those symmetries affect merging, optimization, and weight-space learning.

- **[Unsupervised Model Tree Heritage Recovery](https://arxiv.org/abs/2405.18432)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2405.18432) [![Code](https://img.shields.io/github/stars/eliahuhorwitz/MoTHer?style=flat-square&logo=github&label=Code)](https://github.com/eliahuhorwitz/MoTHer)<br>
  <sub>*Eliahu Horwitz et al.* · 2024-05-28 · 23 citations</sub><br>
  Recovers the fine-tuning genealogy of a model population from weight statistics alone (MoTHer).

- **[Graph Neural Networks for Learning Equivariant Representations of Neural Networks](https://arxiv.org/abs/2403.12143)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2403.12143) [![Code](https://img.shields.io/github/stars/mkofinas/neural-graphs?style=flat-square&logo=github&label=Code)](https://github.com/mkofinas/neural-graphs)<br>
  <sub>*Miltiadis Kofinas et al.* · 2024-03-18 · 83 citations</sub><br>
  Encodes networks as neural graphs and processes them with equivariant GNNs and transformers that handle heterogeneous architectures.

- **[Universal Neural Functionals](https://arxiv.org/abs/2402.05232)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2402.05232) [![Code](https://img.shields.io/github/stars/AllanYangZhou/universal_neural_functional?style=flat-square&logo=github&label=Code)](https://github.com/AllanYangZhou/universal_neural_functional)<br>
  <sub>*Allan Zhou et al.* · 2024-02-07 · 32 citations</sub><br>
  Automatically constructs permutation-equivariant layers for any weight space, including RNNs and transformers, which removes per-architecture design.

- **[Improved Generalization of Weight Space Networks via Augmentations](https://arxiv.org/abs/2402.04081)** [![ICML 2024](https://img.shields.io/badge/ICML_2024-blue?style=flat-square)](https://arxiv.org/abs/2402.04081) [![Code](https://img.shields.io/github/stars/AvivSham/deep-weight-space-augmentations?style=flat-square&logo=github&label=Code)](https://github.com/AvivSham/deep-weight-space-augmentations)<br>
  <sub>*Aviv Shamsian et al.* · 2024-02-06 · 33 citations</sub><br>
  Diagnoses overfitting in weight-space networks and fixes it with symmetry-preserving weight-space augmentations, including MixUp in weight space.

- **[Graph Metanetworks for Processing Diverse Neural Architectures](https://arxiv.org/abs/2312.04501)** [![ICLR 2024](https://img.shields.io/badge/ICLR_2024-blue?style=flat-square)](https://arxiv.org/abs/2312.04501)<br>
  <sub>*Derek Lim et al.* · 2023-12-07 · 82 citations</sub><br>
  Represents a network as a parameter graph so one graph neural network can process weights of diverse architectures (graph metanetworks).

- **[Equivariant Deep Weight Space Alignment](https://arxiv.org/abs/2310.13397)** [![ICML 2024](https://img.shields.io/badge/ICML_2024-blue?style=flat-square)](https://arxiv.org/abs/2310.13397) [![Code](https://img.shields.io/github/stars/AvivNavon/deep-align?style=flat-square&logo=github&label=Code)](https://github.com/AvivNavon/deep-align)<br>
  <sub>*Aviv Navon et al.* · 2023-10-20 · 44 citations</sub><br>
  Learns to align two networks' weights up to permutation with an equivariant metanetwork, replacing costly combinatorial weight matching.

- **[Set-based Neural Network Encoding Without Weight Tying](https://arxiv.org/abs/2305.16625)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2305.16625)<br>
  <sub>*Bruno Andreis et al.* · 2023-05-26 · 11 citations</sub><br>
  Encodes weights of arbitrary architectures as sets, without weight tying, for property prediction across architectures.

- **[Neural Functional Transformers](https://arxiv.org/abs/2305.13546)** [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.13546) [![Code](https://img.shields.io/github/stars/AllanYangZhou/nfn?style=flat-square&logo=github&label=Code)](https://github.com/AllanYangZhou/nfn)<br>
  <sub>*Allan Zhou et al.* · 2023-05-22 · 64 citations</sub><br>
  Builds attention-based neural functional transformers that process weight spaces while respecting their permutation symmetry.

- **[Permutation Equivariant Neural Functionals](https://arxiv.org/abs/2302.14040)** [![NeurIPS 2023](https://img.shields.io/badge/NeurIPS_2023-blue?style=flat-square)](https://arxiv.org/abs/2302.14040) [![Code](https://img.shields.io/github/stars/AllanYangZhou/nfn?style=flat-square&logo=github&label=Code)](https://github.com/AllanYangZhou/nfn)<br>
  <sub>*Allan Zhou et al.* · 2023-02-27 · 114 citations</sub><br>
  Introduces neural functionals: permutation-equivariant layers that take a network's weights as input and output predictions or new weights.

- **[Deep Learning on Implicit Neural Representations of Shapes](https://arxiv.org/abs/2302.05438)** [![ICLR 2023](https://img.shields.io/badge/ICLR_2023-blue?style=flat-square)](https://arxiv.org/abs/2302.05438) [![Code](https://img.shields.io/github/stars/CVLAB-Unibo/inr2vec?style=flat-square&logo=github&label=Code)](https://github.com/CVLAB-Unibo/inr2vec)<br>
  <sub>*Luca De Luigi et al.* · 2023-02-10 · 86 citations</sub><br>
  Embeds the weights of implicit neural representations so downstream deep learning runs on weights instead of on the underlying shapes (inr2vec).

- **[Equivariant Architectures for Learning in Deep Weight Spaces](https://arxiv.org/abs/2301.12780)** [![ICML 2023](https://img.shields.io/badge/ICML_2023-blue?style=flat-square)](https://arxiv.org/abs/2301.12780) [![Code](https://img.shields.io/github/stars/AvivNavon/DWSNets?style=flat-square&logo=github&label=Code)](https://github.com/AvivNavon/DWSNets)<br>
  <sub>*Aviv Navon et al.* · 2023-01-30 · 169 citations</sub><br>
  Characterizes the layers that are equivariant to neuron permutations in MLP weight spaces and builds DWSNets, a founding metanetwork architecture.

- **[From data to functa: Your data point is a function and you can treat it like one](https://arxiv.org/abs/2201.12204)** [![ICML 2022](https://img.shields.io/badge/ICML_2022-blue?style=flat-square)](https://arxiv.org/abs/2201.12204) [![Code](https://img.shields.io/github/stars/deepmind/functa?style=flat-square&logo=github&label=Code)](https://github.com/deepmind/functa)<br>
  <sub>*Emilien Dupont et al.* · 2022-01-28 · 263 citations</sub><br>
  Treats each datapoint as the weights (modulations) of a neural field and runs learning and generation on those weights (functa).

- **[Hyper-Representations: Self-Supervised Representation Learning on Neural Network Weights for Model Characteristic Prediction](https://arxiv.org/abs/2110.15288)** [![NeurIPS 2021](https://img.shields.io/badge/NeurIPS_2021-blue?style=flat-square)](https://arxiv.org/abs/2110.15288) [![Code](https://img.shields.io/github/stars/HSG-AIML/NeurIPS_2021-Weight_Space_Learning?style=flat-square&logo=github&label=Code)](https://github.com/HSG-AIML/NeurIPS_2021-Weight_Space_Learning)<br>
  <sub>*Konstantin Schürholt et al.* · 2021-10-28 · 19 citations</sub><br>
  Self-supervised hyper-representations of model weights that predict model characteristics such as accuracy and hyperparameters.

- **[Predicting Neural Network Accuracy from Weights](https://arxiv.org/abs/2002.11448)** [![arXiv](https://img.shields.io/badge/arXiv-2002.11448-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2002.11448) [![Code](https://img.shields.io/badge/Code-available-success?style=flat-square)](https://github.com/google-research/google-research/tree/master/dnn_predict_accuracy)<br>
  <sub>*Thomas Unterthiner et al.* · 2020-02-26 · 176 citations</sub><br>
  Shows that a network's test accuracy can be predicted from its weights alone, and releases a large dataset of trained CNNs.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="weight-generation"></a>
### Weight Generation (41)

*Hypernetworks and generative models (diffusion, flow matching, autoregressive) that output network weights, including prompt-to-weights and text-to-LoRA.*

- **[Weight-Generative Distillation for Efficient Semantic Filtering](https://arxiv.org/abs/2612.43837)** [![arXiv](https://img.shields.io/badge/arXiv-2612.43837-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.43837)<br>
  <sub>*Zijie Zhao and Ryan Marcus* · 2026-12-27 · 0 citations</sub><br>
  Turns a natural-language filter condition into the weights of a tiny classifier in one hypernetwork pass, a practical database use of prompt-to-weights generation.

- **[NetScribe: Learning to Write Robot Policy Networks from Expert Networks](https://arxiv.org/abs/2612.40615)** [![arXiv](https://img.shields.io/badge/arXiv-2612.40615-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.40615) [![Code](https://img.shields.io/github/stars/primorLee/NetScribe?style=flat-square&logo=github&label=Code)](https://github.com/primorLee/NetScribe)<br>
  <sub>*Wenzhen Li et al.* · 2026-12-23 · 0 citations</sub><br>
  Trains a vision-language model to emit a robot policy's weights as tokens, supervised by a library of verified expert networks, so an instruction and a scene image yield a closed-loop controller with no per-task training.

- **[What the Weights Say and What the Model Knows](https://arxiv.org/abs/2612.35664)** [![arXiv](https://img.shields.io/badge/arXiv-2612.35664-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.35664)<br>
  <sub>*Roy Abel and Shimon Ullman* · 2026-12-21 · 0 citations</sub><br>
  Compares what a document-to-LoRA hypernetwork encodes in its weights with how the model answers, showing that adapter similarity tracks wording while behaviour tracks facts, a warning for reading adapters by distance.

- **[LoRA Parameter Generation: What Works and What Comes Next](https://arxiv.org/abs/2612.32552)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32552-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32552)<br>
  <sub>*Chenjia Li et al.* · 2026-12-19 · 0 citations</sub><br>
  Compares five LoRA generators with simple baselines under one protocol, showing they rival per-task training on seen tasks but generalize poorly to new ones.

- **[The Behavioral Fingerprint: A Meta Universal Approximation Theorem](https://arxiv.org/abs/2612.32444)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32444-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32444)<br>
  <sub>*Maximus Powers* · 2026-12-19 · 0 citations</sub><br>
  Gives theoretical conditions under which a hypernetwork can rebuild a network's weights from its responses to a finite probe set, and when no amount of data or capacity can.

- **[STAGE: Scaling Task-Specific LoRA Generation from Few-Shot Examples](https://arxiv.org/abs/2612.32024)** [![ICLR 2027](https://img.shields.io/badge/ICLR_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.32024)<br>
  <sub>*Md Sajid Ahmed et al.* · 2026-12-19 · 0 citations</sub><br>
  Trains a flow-matching generator on banks of up to 100,000 fitted adapters, giving evidence that few-shot LoRA generation keeps improving as the supply of example weights grows.

- **[PICLAlign: Safety Alignment for Parametric In-Context Learning](https://arxiv.org/abs/2612.31772)** [![arXiv](https://img.shields.io/badge/arXiv-2612.31772-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.31772)<br>
  <sub>*Jinghuai Zhang et al.* · 2026-12-19 · 0 citations</sub><br>
  Reveals that adapters a hypernetwork generates from benign documents can erode safety alignment, and repairs this with a composable safety LoRA or by retuning the generator.

- **[Weight-Space In-Context Reinforcement Learning](https://arxiv.org/abs/2612.24990)** [![arXiv](https://img.shields.io/badge/arXiv-2612.24990-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.24990)<br>
  <sub>*Dan Qiao* · 2026-12-15 · 0 citations</sub><br>
  Has an in-context learner emit the weights of a small standalone MLP policy from interaction history instead of one action per step, so a generated network acts on its own between refreshes and can seed PPO directly.

- **[Tacit: Learning to Learn from a Poor Gradient for Forward-Only Document Internalization](https://arxiv.org/abs/2612.23880)** [![arXiv](https://img.shields.io/badge/arXiv-2612.23880-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.23880) [![Code](https://img.shields.io/github/stars/zhyGuGu/Tacit?style=flat-square&logo=github&label=Code)](https://github.com/zhyGuGu/Tacit)<br>
  <sub>*Zhiyuan Gu et al.* · 2026-12-15 · 0 citations</sub><br>
  Writes a document of any length into a fixed-rank adapter with a meta-trained, forward-only update rule, a middle path between one-shot document-to-LoRA hypernetworks and memory-hungry test-time backpropagation.

- **[Config2Weights: Generating LLM Initializations from Architecture Configurations](https://arxiv.org/abs/2612.18451)** [![arXiv](https://img.shields.io/badge/arXiv-2612.18451-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.18451)<br>
  <sub>*Bedionita Soro et al.* · 2026-12-11 · 0 citations</sub><br>
  Scales weight generation from adapters to whole LLMs by learning from a zoo of pretrained checkpoints to emit initial weights for unseen architecture configurations, including a latent flow over a weight VAE.

- **[vSFT: Learning to Verbally Tune Agents at Test Time](https://arxiv.org/abs/2611.34440)** [![arXiv](https://img.shields.io/badge/arXiv-2611.34440-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.34440)<br>
  <sub>*Qishuai Wen et al.* · 2026-11-25 · 0 citations</sub><br>
  A hypernetwork turns a supervisor's natural-language critique of failed trajectories into low-rank weight updates for the agent, giving a test-time loop from words to weights.

- **[Video-as-Weights: Compiling a Video Once into Parametric and Token Memory](https://arxiv.org/abs/2611.28221)** [![arXiv](https://img.shields.io/badge/arXiv-2611.28221-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.28221)<br>
  <sub>*Wentao Zhang et al.* · 2026-11-20 · 0 citations</sub><br>
  A compiler VLM watches a video and a weight decoder emits LoRA weights for a frozen interpreter VLM, storing the video in parameters instead of a long token cache.

- **[Internalizer: Portable Context-to-Parameter Mapping for Very Large Language Models](https://arxiv.org/abs/2610.11715)** [![arXiv](https://img.shields.io/badge/arXiv-2610.11715-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.11715)<br>
  <sub>*Peter Devine et al.* · 2026-10-08 · 1 citation</sub><br>
  A document-to-LoRA hypernetwork that scales context-to-parameter mapping to a very large target LM.

- **[HyperThink: Text-to-Parameter Hypernetworks for Efficient Reasoning](https://arxiv.org/abs/2610.03039)** [![COLM 2026](https://img.shields.io/badge/COLM_2026-blue?style=flat-square)](https://arxiv.org/abs/2610.03039)<br>
  <sub>*Donggyun Kim et al.* · 2026-10-02 · 1 citation</sub><br>
  Generates question-conditioned parameter updates that amortize long chain-of-thought reasoning into weights.

- **[Permutation-Equivariant Flow Matching for Alignment-Free Neural Weight Generation](https://arxiv.org/abs/2609.32833)** [![arXiv](https://img.shields.io/badge/arXiv-2609.32833-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.32833)<br>
  <sub>*Arkadi Piven et al.* · 2026-09-26 · 1 citation</sub><br>
  Flow matching with a permutation-equivariant velocity field that learns to generate weights from unaligned, independently trained networks.

- **[Scaling Laws for Hypernetwork-Based Knowledge Injection in Large Language Models](https://arxiv.org/abs/2607.19604)** [![arXiv](https://img.shields.io/badge/arXiv-2607.19604-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.19604)<br>
  <sub>*Nischay Dhankhar et al.* · 2026-07-21 · 3 citations</sub><br>
  Scaling laws for hypernetworks that write knowledge into LoRA weights.

- **[Program-as-Weights: A Programming Paradigm for Fuzzy Functions](https://arxiv.org/abs/2607.02512)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2607.02512) [![Code](https://img.shields.io/github/stars/programasweights/programasweights-python?style=flat-square&logo=github&label=Code)](https://github.com/programasweights/programasweights-python)<br>
  <sub>*Wentao Zhang et al.* · 2026-07-02 · 4 citations</sub><br>
  Trains a neural compiler to generate LoRA adapters that edit a frozen interpreter's weights from a natural-language function description.

- **[Doc-to-LoRA: Learning to Instantly Internalize Contexts](https://arxiv.org/abs/2602.15902)** [![arXiv](https://img.shields.io/badge/arXiv-2602.15902-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.15902)<br>
  <sub>*Rujikorn Charakorn et al.* · 2026-02-13 · 101 citations</sub><br>
  A hypernetwork writes a document's content into LoRA weights in one pass, internalizing context without fine-tuning.

- **[SHINE: A Scalable In-Context Hypernetwork for Mapping Context to LoRA in a Single Pass](https://arxiv.org/abs/2602.06358)** [![arXiv](https://img.shields.io/badge/arXiv-2602.06358-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2602.06358) [![Code](https://img.shields.io/github/stars/MuLabPKU/SHINE?style=flat-square&logo=github&label=Code)](https://github.com/MuLabPKU/SHINE)<br>
  <sub>*Yewei Liu et al.* · 2026-02-06 · 53 citations</sub><br>
  Reuses a frozen LLM as an in-context hypernetwork that maps a context directly to LoRA weights.

- **[DeepWeightFlow: Re-Basined Flow Matching for Generating Neural Network Weights](https://arxiv.org/abs/2601.05052)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2601.05052)<br>
  <sub>*Saumya Gupta et al.* · 2026-01-08 · 12 citations</sub><br>
  Flow matching over full network weights, with re-basin alignment, that generates ResNets and ViTs.

- **[Instant Personalized Large Language Model Adaptation via Hypernetwork](https://arxiv.org/abs/2510.16282)** [![ACL 2026](https://img.shields.io/badge/ACL_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.16282)<br>
  <sub>*Zhaoxuan Tan et al.* · 2025-10-18 · 35 citations</sub><br>
  A hypernetwork maps a user profile to a personalized LoRA, with no per-user training.

- **[Text2Weight: Bridging Natural Language and Neural Network Weight Spaces](https://arxiv.org/abs/2508.13633)** [![ACM MM 2025](https://img.shields.io/badge/ACM_MM_2025-blue?style=flat-square)](https://arxiv.org/abs/2508.13633)<br>
  <sub>*Bowen Tian et al.* · 2025-08-19 · 10 citations</sub><br>
  Generates task-specific classifier weights from natural-language descriptions with a text-conditioned diffusion model.

- **[Drag-and-Drop LLMs: Zero-Shot Prompt-to-Weights](https://arxiv.org/abs/2506.16406)** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.16406) [![Code](https://img.shields.io/github/stars/jerryliang24/Drag-and-Drop-LLMs?style=flat-square&logo=github&label=Code)](https://github.com/jerryliang24/Drag-and-Drop-LLMs)<br>
  <sub>*Zhiyuan Liang et al.* · 2025-06-19 · 48 citations</sub><br>
  Maps a handful of unlabeled task prompts directly to full LoRA weight sets with a generator, skipping per-task training.

- **[Generative Modeling of Weights: Generalization or Memorization?](https://arxiv.org/abs/2506.07998)** [![arXiv](https://img.shields.io/badge/arXiv-2506.07998-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.07998) [![Code](https://img.shields.io/github/stars/boyazeng/weight_memorization?style=flat-square&logo=github&label=Code)](https://github.com/boyazeng/weight_memorization)<br>
  <sub>*Boya Zeng et al.* · 2025-06-09 · 21 citations</sub><br>
  Finds that current weight-generative models largely memorize their training checkpoints instead of generating novel weights.

- **[Text-to-LoRA: Instant Transformer Adaption](https://arxiv.org/abs/2506.06105)** [![ICML 2025](https://img.shields.io/badge/ICML_2025-blue?style=flat-square)](https://arxiv.org/abs/2506.06105) [![Code](https://img.shields.io/github/stars/SakanaAI/text-to-lora?style=flat-square&logo=github&label=Code)](https://github.com/SakanaAI/text-to-lora)<br>
  <sub>*Rujikorn Charakorn et al.* · 2025-06-06 · 120 citations</sub><br>
  A hypernetwork maps a natural-language task description to LoRA weights for an LLM in a single forward pass.

- **[Instruction-Guided Autoregressive Neural Network Parameter Generation](https://arxiv.org/abs/2504.02012)** [![arXiv](https://img.shields.io/badge/arXiv-2504.02012-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2504.02012)<br>
  <sub>*Soro Bedionita et al.* · 2025-04-02 · 7 citations</sub><br>
  An autoregressive, instruction-guided generator that produces network parameters token by token across architectures (IGPG).

- **[ORAL: Prompting Your Large-Scale LoRAs via Conditional Recurrent Diffusion](https://arxiv.org/abs/2503.24354)** [![arXiv](https://img.shields.io/badge/arXiv-2503.24354-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2503.24354)<br>
  <sub>*Rana Muhammad Shahroz Khan et al.* · 2025-03-31 · 11 citations</sub><br>
  Conditional recurrent diffusion that generates LoRA weights for large models from prompts (ORAL).

- **[Flow to Learn: Flow Matching on Neural Network Parameters](https://arxiv.org/abs/2503.19371)** [![ICLR 2025 Workshop](https://img.shields.io/badge/ICLR_2025_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2503.19371)<br>
  <sub>*Daniel Saragih et al.* · 2025-03-25 · 5 citations</sub><br>
  Applies flow matching to network parameters, generating weights that act as good initializations or finished models.

- **[Recurrent Diffusion for Large-Scale Parameter Generation](https://arxiv.org/abs/2501.11587)** [![arXiv](https://img.shields.io/badge/arXiv-2501.11587-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.11587)<br>
  <sub>*Kai Wang et al.* · 2025-01-20 · 21 citations</sub><br>
  Generates parameters of large models by recurrently diffusing over tokenized weight chunks (RPG).

- **[Generative Adapter: Contextualizing Language Models in Parameters with A Single Forward Pass](https://arxiv.org/abs/2411.05877)** [![arXiv](https://img.shields.io/badge/arXiv-2411.05877-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2411.05877)<br>
  <sub>*Tong Chen et al.* · 2024-11-08 · 46 citations</sub><br>
  Maps a context to adapter weights in a single forward pass, so a frozen LM absorbs new information without fine-tuning.

- **[Diffusion-Based Neural Network Weights Generation](https://arxiv.org/abs/2402.18153)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2402.18153)<br>
  <sub>*Bedionita Soro et al.* · 2024-02-28 · 64 citations</sub><br>
  Dataset-conditioned latent diffusion over weights that generates models for new tasks, including LLM layers (D2NWG).

- **[Neural Network Diffusion](https://arxiv.org/abs/2402.13144)** [![arXiv](https://img.shields.io/badge/arXiv-2402.13144-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.13144) [![Code](https://img.shields.io/github/stars/NUS-HPC-AI-Lab/Neural-Network-Diffusion?style=flat-square&logo=github&label=Code)](https://github.com/NUS-HPC-AI-Lab/Neural-Network-Diffusion)<br>
  <sub>*Kai Wang et al.* · 2024-02-20 · 84 citations</sub><br>
  Shows that a latent diffusion model trained on checkpoints generates high-performing network parameters (p-diff).

- **[HyperDreamBooth: HyperNetworks for Fast Personalization of Text-to-Image Models](https://arxiv.org/abs/2307.06949)** [![CVPR 2024](https://img.shields.io/badge/CVPR_2024-blue?style=flat-square)](https://arxiv.org/abs/2307.06949)<br>
  <sub>*Nataniel Ruiz et al.* · 2023-07-13 · 293 citations</sub><br>
  A hypernetwork predicts personalization weights for a text-to-image model from a single face image (HyperDreamBooth).

- **[HyperDiffusion: Generating Implicit Neural Fields with Weight-Space Diffusion](https://arxiv.org/abs/2303.17015)** [![ICCV 2023](https://img.shields.io/badge/ICCV_2023-blue?style=flat-square)](https://arxiv.org/abs/2303.17015) [![Code](https://img.shields.io/github/stars/Rgtemze/HyperDiffusion?style=flat-square&logo=github&label=Code)](https://github.com/Rgtemze/HyperDiffusion)<br>
  <sub>*Ziya Erkoç et al.* · 2023-03-29 · 211 citations</sub><br>
  Runs diffusion directly on the weights of neural fields to generate new 3D shapes and 4D sequences (HyperDiffusion).

- **[Can We Scale Transformers to Predict Parameters of Diverse ImageNet Models?](https://arxiv.org/abs/2303.04143)** [![ICML 2023](https://img.shields.io/badge/ICML_2023-blue?style=flat-square)](https://arxiv.org/abs/2303.04143) [![Code](https://img.shields.io/github/stars/SamsungSAILMontreal/ghn3?style=flat-square&logo=github&label=Code)](https://github.com/SamsungSAILMontreal/ghn3)<br>
  <sub>*Boris Knyazev et al.* · 2023-03-07 · 43 citations</sub><br>
  Scales graph hypernetworks with transformers to predict initial parameters for diverse ImageNet models (GHN-3).

- **[HINT: Hypernetwork Instruction Tuning for Efficient Zero- & Few-Shot Generalisation](https://arxiv.org/abs/2212.10315)** [![ACL 2023](https://img.shields.io/badge/ACL_2023-blue?style=flat-square)](https://arxiv.org/abs/2212.10315) [![Code](https://img.shields.io/github/stars/allenai/hyper-task-descriptions?style=flat-square&logo=github&label=Code)](https://github.com/allenai/hyper-task-descriptions)<br>
  <sub>*Hamish Ivison et al.* · 2022-12-20 · 45 citations</sub><br>
  A hypernetwork turns a task instruction into parameter-efficient module weights once, so the instruction need not be reprocessed (HINT).

- **[HyperTuning: Toward Adapting Large Language Models without Back-propagation](https://arxiv.org/abs/2211.12485)** [![ICML 2023](https://img.shields.io/badge/ICML_2023-blue?style=flat-square)](https://arxiv.org/abs/2211.12485)<br>
  <sub>*Jason Phang et al.* · 2022-11-22 · 79 citations</sub><br>
  Uses an LLM as a hypernetwork that produces adapter parameters from few-shot examples, adapting a model without backpropagation (HyperTuning).

- **[Hyper-Representations as Generative Models: Sampling Unseen Neural Network Weights](https://arxiv.org/abs/2209.14733)** [![NeurIPS 2022](https://img.shields.io/badge/NeurIPS_2022-blue?style=flat-square)](https://arxiv.org/abs/2209.14733) [![Code](https://img.shields.io/github/stars/HSG-AIML/NeurIPS_2022-Generative_Hyper_Representations?style=flat-square&logo=github&label=Code)](https://github.com/HSG-AIML/NeurIPS_2022-Generative_Hyper_Representations)<br>
  <sub>*Konstantin Schürholt et al.* · 2022-09-29 · 99 citations</sub><br>
  Samples new working network weights from generative hyper-representations learned on model zoos.

- **[Learning to Learn with Generative Models of Neural Network Checkpoints](https://arxiv.org/abs/2209.12892)** [![arXiv](https://img.shields.io/badge/arXiv-2209.12892-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2209.12892) [![Code](https://img.shields.io/github/stars/wpeebles/G.pt?style=flat-square&logo=github&label=Code)](https://github.com/wpeebles/G.pt)<br>
  <sub>*William Peebles et al.* · 2022-09-26 · 128 citations</sub><br>
  Trains a generative model on checkpoints that, given a target loss or return, writes parameters reaching it in one step (G.pt).

- **[Parameter Prediction for Unseen Deep Architectures](https://arxiv.org/abs/2110.13100)** [![NeurIPS 2021](https://img.shields.io/badge/NeurIPS_2021-blue?style=flat-square)](https://arxiv.org/abs/2110.13100) [![Code](https://img.shields.io/github/stars/facebookresearch/ppuda?style=flat-square&logo=github&label=Code)](https://github.com/facebookresearch/ppuda)<br>
  <sub>*Boris Knyazev et al.* · 2021-10-25 · 126 citations</sub><br>
  A graph hypernetwork that predicts parameters for unseen architectures in one forward pass (GHN-2).

- **[HyperNetworks](https://arxiv.org/abs/1609.09106)** [![ICLR 2017](https://img.shields.io/badge/ICLR_2017-blue?style=flat-square)](https://arxiv.org/abs/1609.09106)<br>
  <sub>*David Ha et al.* · 2016-09-27 · 2,256 citations</sub><br>
  Introduces hypernetworks, small networks that generate the weights of a larger main network.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="weight-based-interpretability"></a>
### Weight-Based Interpretability (30)

*Reading what a network computes directly from its parameters, including parameter decomposition and circuit-level weight edits.*

- **[RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded](https://arxiv.org/abs/2612.45376)** [![arXiv](https://img.shields.io/badge/arXiv-2612.45376-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.45376) [![Code](https://img.shields.io/github/stars/ely2ba/rl-can-be-unscrambled?style=flat-square&logo=github&label=Code)](https://github.com/ely2ba/rl-can-be-unscrambled)<br>
  <sub>*Ely Sheikh* · 2026-12-28 · 0 citations</sub><br>
  Uses the weight change between two RL checkpoints as evidence of which responses were really rewarded, so a developer's training claims can be checked against the weights.

- **[Unveil: Detecting Disguised Refusal Removal in Language Models](https://arxiv.org/abs/2612.47488)** [![arXiv](https://img.shields.io/badge/arXiv-2612.47488-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.47488) [![Code](https://img.shields.io/github/stars/paultrust26/UNVEIL?style=flat-square&logo=github&label=Code)](https://github.com/paultrust26/UNVEIL)<br>
  <sub>*Paul Trust* · 2026-12-27 · 0 citations</sub><br>
  Detects abliterated checkpoints from weights even when the edit is hidden behind function-preserving reparameterizations, by undoing those symmetries before looking for low-rank removals.

- **[LoCUS: Causally Localizing Concepts in the Weights of Vision Encoders](https://arxiv.org/abs/2612.22145)** [![arXiv](https://img.shields.io/badge/arXiv-2612.22145-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22145)<br>
  <sub>*Francesco Gentile et al.* · 2026-12-14 · 0 citations</sub><br>
  Finds a concept as a sparse set of low-rank slices of existing weight matrices rather than whole neurons or heads, so removing it is a precise weight edit that sidesteps superposition.

- **[Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition](https://arxiv.org/abs/2612.00458)** [![EACL 2027](https://img.shields.io/badge/EACL_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.00458) [![Code](https://img.shields.io/github/stars/aisilab/spd-circuitry?style=flat-square&logo=github&label=Code)](https://github.com/aisilab/spd-circuitry)<br>
  <sub>*Knud Rasmus Sønderbek et al.* · 2026-11-30 · 0 citations</sub><br>
  Adds a weights-only check of what each SPD subcomponent reads, writes and routes downstream, showing that a sparse importance assignment can coexist with a mechanism that is still spread across subcomponents.

- **[Interpreting Language Model Parameters](https://arxiv.org/abs/2610.20748)** [![arXiv](https://img.shields.io/badge/arXiv-2610.20748-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.20748) [![Code](https://img.shields.io/github/stars/goodfire-ai/param-decomp?style=flat-square&logo=github&label=Code)](https://github.com/goodfire-ai/param-decomp)<br>
  <sub>*Lucius Bushnaq et al.* · 2026-10-14 · 7 citations</sub><br>
  Decomposes a 67M-parameter language model's weights into rank-one subcomponents and uses them to edit behaviour.

- **[Weights Read and Write Features: Scalable Parameter Decomposition Grounded in Activation Space](https://arxiv.org/abs/2609.37731)** [![arXiv](https://img.shields.io/badge/arXiv-2609.37731-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2609.37731)<br>
  <sub>*Tue M. Cao et al.* · 2026-09-29 · 0 citations</sub><br>
  Grounds parameter decomposition in activation features and scales it to an 8B LLM, yielding editable weight components.

- **[Sparse Weight Decomposition for Efficient Circuit Extraction](https://arxiv.org/abs/2608.03913)** [![arXiv](https://img.shields.io/badge/arXiv-2608.03913-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.03913)<br>
  <sub>*Chuanhao Yan et al.* · 2026-08-04 · 4 citations</sub><br>
  Factorizes pretrained weights into sparse factors that serve as circuit units.

- **[Individual Parameters in Weight-Sparse Transformers Appear Interpretable](https://arxiv.org/abs/2607.02964)** [![arXiv](https://img.shields.io/badge/arXiv-2607.02964-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2607.02964)<br>
  <sub>*Arnau Marin-Llobet and Stefan Heimersheim* · 2026-07-03 · 2 citations</sub><br>
  Automatically describes when individual weights in weight-sparse transformers matter, and finds many of them interpretable.

- **[Targeted Recovery of Weight-Space Mechanisms From Neural Networks](https://arxiv.org/abs/2607.13047)** [![ICML 2026 Workshop](https://img.shields.io/badge/ICML_2026_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2607.13047)<br>
  <sub>*Antoine Vigouroux and Lee Sharkey* · 2026-06-19 · 3 citations</sub><br>
  Makes parameter decomposition affordable by recovering only the weight components behind chosen inputs, enough to surgically ablate and rewire memorized sequences in a transformer.

- **[Spectral Query-Key Product Weight Steering for Training-Free VLM Hallucination Mitigation](https://arxiv.org/abs/2606.20419)** [![EMNLP 2026](https://img.shields.io/badge/EMNLP_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.20419)<br>
  <sub>*Karn Tiwari et al.* · 2026-06-18 · 1 citation</sub><br>
  A data-free weight edit that suppresses dominant query-key singular modes to reduce VLM hallucination.

- **[When Are Two Networks the Same? Tensor Similarity for Mechanistic Interpretability](https://arxiv.org/abs/2605.15183)** [![arXiv](https://img.shields.io/badge/arXiv-2605.15183-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.15183) [![Code](https://img.shields.io/github/stars/tdooms/tensor-similarity?style=flat-square&logo=github&label=Code)](https://github.com/tdooms/tensor-similarity)<br>
  <sub>*ML Nissen Gonzalez et al.* · 2026-05-14 · 2 citations</sub><br>
  A symmetry-invariant similarity between tensor-network weights that measures functional equivalence without data.

- **[Spectral Geometry of LoRA Adapters Encodes Training Objective and Predicts Harmful Compliance](https://arxiv.org/abs/2604.08844)** [![arXiv](https://img.shields.io/badge/arXiv-2604.08844-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2604.08844) [![Code](https://img.shields.io/github/stars/roip/task-geometry-experiment-results?style=flat-square&logo=github&label=Code)](https://github.com/roip/task-geometry-experiment-results)<br>
  <sub>*Roi Paul* · 2026-04-10 · 4 citations</sub><br>
  Shows that the spectral geometry of LoRA deltas reveals the training objective and predicts harmful compliance.

- **[Disentangling MLP Neuron Weights in Vocabulary Space](https://arxiv.org/abs/2604.06005)** [![COLM 2026](https://img.shields.io/badge/COLM_2026-blue?style=flat-square)](https://arxiv.org/abs/2604.06005)<br>
  <sub>*Asaf Avrahamy et al.* · 2026-04-07 · 5 citations</sub><br>
  Rotates MLP neuron weights in vocabulary space to disentangle them into interpretable channels, with no data or forward pass (ROTATE).

- **[From Weights to Concepts: Data-Free Interpretability of CLIP via Singular Vector Decomposition](https://arxiv.org/abs/2603.24653)** [![CVPR 2026](https://img.shields.io/badge/CVPR_2026-blue?style=flat-square)](https://arxiv.org/abs/2603.24653) [![Code](https://img.shields.io/github/stars/frangente/sith?style=flat-square&logo=github&label=Code)](https://github.com/frangente/sith)<br>
  <sub>*Francesco Gentile et al.* · 2026-03-25 · 7 citations</sub><br>
  Interprets CLIP attention heads data-free by reading their value-output singular vectors as sparse concept combinations (SITH).

- **[What Does a Sparse Autoencoder Feature Do? A Weight-Based Account](https://arxiv.org/abs/2601.22447)** [![NeurIPS 2026](https://img.shields.io/badge/NeurIPS_2026-blue?style=flat-square)](https://arxiv.org/abs/2601.22447) [![Code](https://img.shields.io/github/stars/ArkciaTheDragon/what-sae-features-do?style=flat-square&logo=github&label=Code)](https://github.com/ArkciaTheDragon/what-sae-features-do)<br>
  <sub>*Yiting Liu and Zhi-Hong Deng* · 2026-01-30 · 0 citations</sub><br>
  Explains what SAE features do from model weights alone, without activation data.

- **[Weight-sparse transformers have interpretable circuits](https://arxiv.org/abs/2511.13653)** [![arXiv](https://img.shields.io/badge/arXiv-2511.13653-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2511.13653)<br>
  <sub>*Leo Gao et al.* · 2025-11-17 · 59 citations</sub><br>
  Trains transformers with mostly-zero weights so that their circuits are small enough to read off the weights.

- **[Decomposition of Small Transformer Models](https://arxiv.org/abs/2511.08854)** [![NeurIPS 2025 Workshop](https://img.shields.io/badge/NeurIPS_2025_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2511.08854)<br>
  <sub>*Casper L. Christensen and Logan Riggs* · 2025-11-12 · 2 citations</sub><br>
  Applies stochastic parameter decomposition to small transformers, recovering mechanisms such as induction heads in weights.

- **[Backdoor Unlearning by Linear Task Decomposition](https://arxiv.org/abs/2510.14845)** [![arXiv](https://img.shields.io/badge/arXiv-2510.14845-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2510.14845)<br>
  <sub>*Amel Abdelraheem et al.* · 2025-10-16 · 1 citation</sub><br>
  Finds backdoors disentangled in weight space and removes them by subtracting a task-vector-like direction.

- **[Preserving Bilinear Weight Spectra with a Signed and Shrunk Quadratic Activation Function](https://arxiv.org/abs/2509.01874)** [![arXiv](https://img.shields.io/badge/arXiv-2509.01874-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.01874)<br>
  <sub>*Jason Abohwo and Thomas Mosen* · 2025-09-02 · 0 citations</sub><br>
  An activation function that keeps gated MLPs spectrally interpretable from their weights at competitive performance.

- **[Watch the Weights: Unsupervised monitoring and control of fine-tuned LLMs](https://arxiv.org/abs/2508.00161)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2508.00161)<br>
  <sub>*Ziqian Zhong and Aditi Raghunathan* · 2025-07-31 · 26 citations</sub><br>
  Reads new behaviours such as backdoors or unlearning from the top singular vectors of fine-tuning weight diffs.

- **[Stochastic Parameter Decomposition](https://arxiv.org/abs/2506.20790)** [![arXiv](https://img.shields.io/badge/arXiv-2506.20790-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2506.20790) [![Code](https://img.shields.io/github/stars/goodfire-ai/spd?style=flat-square&logo=github&label=Code)](https://github.com/goodfire-ai/spd)<br>
  <sub>*Lucius Bushnaq et al.* · 2025-06-25 · 18 citations</sub><br>
  A more scalable and robust successor to attribution-based parameter decomposition (SPD).

- **[Compositionality Unlocks Deep Interpretable Models](https://arxiv.org/abs/2504.02667)** [![arXiv](https://img.shields.io/badge/arXiv-2504.02667-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2504.02667)<br>
  <sub>*Thomas Dooms et al.* · 2025-04-03 · 6 citations</sub><br>
  A tensor-network architecture whose computations can be read from its weights by diagonalization.

- **[Interpretability in Parameter Space: Minimizing Mechanistic Description Length with Attribution-based Parameter Decomposition](https://arxiv.org/abs/2501.14926)** [![arXiv](https://img.shields.io/badge/arXiv-2501.14926-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2501.14926) [![Code](https://img.shields.io/github/stars/ApolloResearch/apd?style=flat-square&logo=github&label=Code)](https://github.com/ApolloResearch/apd)<br>
  <sub>*Dan Braun et al.* · 2025-01-24 · 31 citations</sub><br>
  Decomposes a network's parameters into faithful, minimal, and simple mechanism components (APD).

- **[PEFTGuard: Detecting Backdoor Attacks Against Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2411.17453)** [![IEEE S&P 2025](https://img.shields.io/badge/IEEE_S%26P_2025-blue?style=flat-square)](https://arxiv.org/abs/2411.17453)<br>
  <sub>*Zhen Sun et al.* · 2024-11-26 · 55 citations</sub><br>
  Detects backdoored PEFT adapters with a classifier on adapter weights, and releases a benchmark of thousands of adapters (PEFTGuard).

- **[Solving Trojan Detection Competitions with Linear Weight Classification](https://arxiv.org/abs/2411.03445)** [![arXiv](https://img.shields.io/badge/arXiv-2411.03445-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2411.03445)<br>
  <sub>*Todd Huster et al.* · 2024-11-05 · 6 citations</sub><br>
  Shows that a linear classifier on preprocessed weights solves many trojan-detection benchmarks.

- **[Bilinear MLPs enable weight-based mechanistic interpretability](https://arxiv.org/abs/2410.08417)** [![ICLR 2025](https://img.shields.io/badge/ICLR_2025-blue?style=flat-square)](https://arxiv.org/abs/2410.08417)<br>
  <sub>*Michael T. Pearce et al.* · 2024-10-10 · 42 citations</sub><br>
  Shows that bilinear MLPs can be interpreted directly from weights by eigendecomposing their interaction tensors, with no data.

- **[Talking Heads: Understanding Inter-layer Communication in Transformer Language Models](https://arxiv.org/abs/2406.09519)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2406.09519) [![Code](https://img.shields.io/github/stars/jmerullo/talking_heads?style=flat-square&logo=github&label=Code)](https://github.com/jmerullo/talking_heads)<br>
  <sub>*Jack Merullo et al.* · 2024-06-13 · 59 citations</sub><br>
  Finds low-rank communication channels between attention heads from SVDs of weight matrices and edits them to change behaviour.

- **[Analyzing Transformers in Embedding Space](https://arxiv.org/abs/2209.02535)** [![ACL 2023](https://img.shields.io/badge/ACL_2023-blue?style=flat-square)](https://arxiv.org/abs/2209.02535) [![Code](https://img.shields.io/github/stars/guyd1995/embedding-space?style=flat-square&logo=github&label=Code)](https://github.com/guyd1995/embedding-space)<br>
  <sub>*Guy Dar et al.* · 2022-09-06 · 180 citations</sub><br>
  Projects all transformer parameters into the embedding space so weights can be read directly without running inputs.

- **[Transformer Feed-Forward Layers Build Predictions by Promoting Concepts in the Vocabulary Space](https://arxiv.org/abs/2203.14680)** [![EMNLP 2022](https://img.shields.io/badge/EMNLP_2022-blue?style=flat-square)](https://arxiv.org/abs/2203.14680)<br>
  <sub>*Mor Geva et al.* · 2022-03-28 · 733 citations</sub><br>
  Reads FFN value vectors by projecting them onto the vocabulary, and uses the reading to switch off weights that promote toxic tokens.

- **[Transformer Feed-Forward Layers Are Key-Value Memories](https://arxiv.org/abs/2012.14913)** [![EMNLP 2021](https://img.shields.io/badge/EMNLP_2021-blue?style=flat-square)](https://arxiv.org/abs/2012.14913) [![Code](https://img.shields.io/github/stars/mega002/ff-layers?style=flat-square&logo=github&label=Code)](https://github.com/mega002/ff-layers)<br>
  <sub>*Mor Geva et al.* · 2020-12-29 · 2,013 citations</sub><br>
  Shows that FFN layers act as key-value memories whose weight rows can be read as input patterns and output distributions, the basis for MLP-targeted editing.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="resources"></a>
## 🧰 Resources

> Benchmarks, datasets, tools, model zoos, and surveys.

<a id="benchmarks-datasets-tools-and-model-zoos"></a>
### Benchmarks, Datasets, Tools and Model Zoos (32)

*Evaluation suites for weight-space programming, weight edits and merges, software for manipulating weights, and collections of trained networks for weight-space research.*

- **[Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849)** [![arXiv](https://img.shields.io/badge/arXiv-2612.36849-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.36849) [![Code](https://img.shields.io/github/stars/MingxuanLiu147/know-surgery?style=flat-square&logo=github&label=Code)](https://github.com/MingxuanLiu147/know-surgery)<br>
  <sub>*Mingxuan Liu et al.* · 2026-12-22 · 0 citations</sub><br>
  Puts knowledge injection, editing and unlearning behind one interface with ready-made agent skills, so a coding agent can run and audit weight updates and compare their side effects.

- **[Parametric Studio: Interactive Parameter-Space Exploration for Understanding Large Language Models](https://arxiv.org/abs/2612.32329)** [![EACL 2027 (System Demonstrations)](https://img.shields.io/badge/EACL_2027_%28System_Demonstrations%29-blue?style=flat-square)](https://arxiv.org/abs/2612.32329) [![Code](https://img.shields.io/github/stars/SSU-NLP/parametric-studio?style=flat-square&logo=github&label=Code)](https://github.com/SSU-NLP/parametric-studio)<br>
  <sub>*Doyun Kim et al.* · 2026-12-19 · 0 citations</sub><br>
  An interactive tool for locating capability-specific parameter regions in an LLM and turning them up or down with knobs to see how behaviour changes.

- **[ParameterWord: A Word-like System for Parametric Documents](https://arxiv.org/abs/2612.32195)** [![arXiv](https://img.shields.io/badge/arXiv-2612.32195-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.32195) [![Code](https://img.shields.io/github/stars/FengxianJi/ParameterWord?style=flat-square&logo=github&label=Code)](https://github.com/FengxianJi/ParameterWord)<br>
  <sub>*Fengxian Ji et al.* · 2026-12-19 · 0 citations</sub><br>
  A tool and edit-event dataset for keeping knowledge stored in adapters up to date, recompiling only the parameter blocks whose source text was revised.

- **[ParaGen-Bench: A Benchmark for Neural Network Parameter Generation](https://arxiv.org/abs/2612.31592)** [![ICLR 2027](https://img.shields.io/badge/ICLR_2027-blue?style=flat-square)](https://arxiv.org/abs/2612.31592) [![Code](https://img.shields.io/github/stars/ResurrectionV/ParaGen-Bench?style=flat-square&logo=github&label=Code)](https://github.com/ResurrectionV/ParaGen-Bench)<br>
  <sub>*Chenjia Li et al.* · 2026-12-18 · 0 citations</sub><br>
  Provides 44,000 checkpoints over 41 architectures with paired prompts, so diffusion, hypernetwork and LLM-conditioned weight generators can be compared on common ground.

- **[Weight-Space Programming Needs a Standard Library](https://arxiv.org/abs/2612.22773)** [![arXiv](https://img.shields.io/badge/arXiv-2612.22773-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.22773) [![Code](https://img.shields.io/github/stars/Exorust/wsp-toolkit?style=flat-square&logo=github&label=Code)](https://github.com/Exorust/wsp-toolkit)<br>
  <sub>*Chandrahas Aroori and Kirah Sapong* · 2026-12-14 · 0 citations</sub><br>
  Packages reusable static weight-analysis and patching primitives (wsp_toolkit) that coding agents call over MCP or Python, and shows they make WeightBench repairs far more reliable and cheaper than raw agents.

- **[AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights](https://arxiv.org/abs/2612.06726)** [![arXiv](https://img.shields.io/badge/arXiv-2612.06726-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.06726) [![Code](https://img.shields.io/github/stars/chi2liu/awe-bench?style=flat-square&logo=github&label=Code)](https://github.com/chi2liu/awe-bench)<br>
  <sub>*Chi Liu et al.* · 2026-12-04 · 7 citations</sub><br>
  Moves agent-driven weight editing from single demos to repeated, audited runs across twelve editor LLMs and finds that strict success is rare and seldom reproducible, a sobering baseline for WSP claims.

- **[Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?](https://arxiv.org/abs/2612.04093)** [![arXiv](https://img.shields.io/badge/arXiv-2612.04093-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.04093) [![Code](https://img.shields.io/github/stars/HeartyHaven/Bench-DoReMi?style=flat-square&logo=github&label=Code)](https://github.com/HeartyHaven/Bench-DoReMi)<br>
  <sub>*Lang Gao et al.* · 2026-12-02 · 1 citation</sub><br>
  A benchmark of 65 faulty domain models for LLM weight repair that varies tool access and how much the LLM is told about the fault, showing that repair largely collapses when the LLM sees only the weights.

- **[Bench the Weights: Can AI Agents Debug Neural Networks?](https://arxiv.org/abs/2611.37936)** [![arXiv](https://img.shields.io/badge/arXiv-2611.37936-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.37936) [![Code](https://img.shields.io/github/stars/Rhine-AI-Lab/BenchTheWeights?style=flat-square&logo=github&label=Code)](https://github.com/Rhine-AI-Lab/BenchTheWeights)<br>
  <sub>*Robin Faro et al.* · 2026-11-27 · 6 citations</sub><br>
  Turns weight-space debugging into a scored contest, where agents must find and reverse a few hidden weight-level bugs in real pretrained networks using only forward passes, and compares 19 frontier agents on how much lost performance they recover.

- **[How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models](https://arxiv.org/abs/2611.36676)** [![arXiv](https://img.shields.io/badge/arXiv-2611.36676-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.36676) [![Code](https://img.shields.io/github/stars/MoreiraP12/OpenWSP?style=flat-square&logo=github&label=Code)](https://github.com/MoreiraP12/OpenWSP)<br>
  <sub>*Pedro Moreira and Leonida Lumburovska* · 2026-11-26 · 9 citations</sub><br>
  Benchmarks LLM agents at reading and rewriting the weights of small open language models, from inferring how a model was modified to installing new facts or skills, and shows a wide gap between frontier and open-weights editors.

- **[WeightBench: Evaluating Language Models as Weight-Space Programmers](https://arxiv.org/abs/2611.18553)** [![arXiv](https://img.shields.io/badge/arXiv-2611.18553-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.18553) [![Code](https://img.shields.io/github/stars/Aayush-Marasini/WeightBench?style=flat-square&logo=github&label=Code)](https://github.com/Aayush-Marasini/WeightBench)<br>
  <sub>*Aayush Marasini et al.* · 2026-11-13 · 38 citations</sub><br>
  A benchmark of reading, repairing, and writing tasks that scores LLMs as weight-space programmers, from tiny policies up to 7B language models, including edits that should be refused as impossible.

- **[wsplab: Weight-space programming, end to end](https://github.com/Ahmedn1/wsplab)** [![Software (open source)](https://img.shields.io/badge/Software_%28open_source%29-blue?style=flat-square)](https://github.com/Ahmedn1/wsplab) [![Code](https://img.shields.io/github/stars/Ahmedn1/wsplab?style=flat-square&logo=github&label=Code)](https://github.com/Ahmedn1/wsplab)<br>
  <sub>*Ahmed Dawod* · 2026-11-09</sub><br>
  An independent open-source harness that runs a whole weight-space programming job on any PyTorch network, from baseline scoring through a sandboxed LLM editor to held-out verification and a shareable weight patch.

- **[dspy-wsp: Weight-space programming as a DSPy optimizer](https://github.com/cmpnd-ai/dspy-wsp)** [![Software (Cmpnd)](https://img.shields.io/badge/Software_%28Cmpnd%29-blue?style=flat-square)](https://github.com/cmpnd-ai/dspy-wsp) [![Code](https://img.shields.io/github/stars/cmpnd-ai/dspy-wsp?style=flat-square&logo=github&label=Code)](https://github.com/cmpnd-ai/dspy-wsp)<br>
  <sub>*Drew Breunig* · 2026-11-08</sub><br>
  Packages weight-space programming as a drop-in DSPy optimizer, where a frontier writer model edits a small student model's weights in a sandbox against your program's metric and returns the edit as a patch.

- **[IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection](https://arxiv.org/abs/2611.08647)** [![arXiv](https://img.shields.io/badge/arXiv-2611.08647-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.08647) [![Code](https://img.shields.io/github/stars/hcltech-robotics/iwibench?style=flat-square&logo=github&label=Code)](https://github.com/hcltech-robotics/iwibench)<br>
  <sub>*Chris von Csefalvay et al.* · 2026-11-05 · 12 citations</sub><br>
  Benchmarks an editor LLM that changes a target language model's behaviour only through read-weight and write-weight tools, with no gradients.

- **[A Night at the LLM Zoo: Data Conditioned Flow Matching for Generating Pretrained LLM Weights](https://arxiv.org/abs/2611.07103)** [![arXiv](https://img.shields.io/badge/arXiv-2611.07103-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2611.07103) [![Code](https://img.shields.io/github/stars/ScottBiggs2/A-Night-at-the-LLM-Zoo?style=flat-square&logo=github&label=Code)](https://github.com/ScottBiggs2/A-Night-at-the-LLM-Zoo)<br>
  <sub>*Scott Biggs et al.* · 2026-11-04 · 0 citations</sub><br>
  Releases hundreds of GPT-2-scale models trained on controlled data mixtures and a data-conditioned flow-matching model of their weights.

- **[BrainSurgery: Reproducible and Flexible Declarative Weight Manipulations for Model Editing and Upcycling](https://arxiv.org/abs/2606.09707)** [![arXiv](https://img.shields.io/badge/arXiv-2606.09707-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2606.09707)<br>
  <sub>*Gianluca Barmina et al.* · 2026-06-08 · 0 citations</sub><br>
  Tool that expresses checkpoint surgery (merging, low-rank rewriting, casting, upcycling) as declarative, reproducible plans over weight tensors.

- **[Do Text Edits Generalize to Visual Generation? Benchmarking Cross-Modal Knowledge Editing in UMMs](https://arxiv.org/abs/2606.00477)** [![ICML 2026](https://img.shields.io/badge/ICML_2026-blue?style=flat-square)](https://arxiv.org/abs/2606.00477) [![Code](https://img.shields.io/github/stars/gxx27/UniKE?style=flat-square&logo=github&label=Code)](https://github.com/gxx27/UniKE)<br>
  <sub>*Xin Gao et al.* · 2026-05-30 · 6 citations</sub><br>
  Benchmark showing that text-side weight edits in unified multimodal models rarely carry over to image generation (UniKE).

- **[Are We Evaluating the Edit Locality of LLM Model Editing Properly?](https://arxiv.org/abs/2601.17343)** [![arXiv](https://img.shields.io/badge/arXiv-2601.17343-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2601.17343)<br>
  <sub>*Wei Liu et al.* · 2026-01-24 · 12 citations</sub><br>
  Shows that standard CounterFact and zsRE locality metrics are insensitive, and proposes a better protocol for measuring edit locality.

- **[KnowledgeSmith: Uncovering Knowledge Updating in LLMs with Model Editing and Unlearning](https://arxiv.org/abs/2510.02392)** [![ICLR 2026](https://img.shields.io/badge/ICLR_2026-blue?style=flat-square)](https://arxiv.org/abs/2510.02392) [![Code](https://img.shields.io/github/stars/AIFrontierLab/KnowledgeSmith?style=flat-square&logo=github&label=Code)](https://github.com/AIFrontierLab/KnowledgeSmith)<br>
  <sub>*Yinyi Luo et al.* · 2025-10-01 · 6 citations</sub><br>
  A unified framework and graph-structured benchmark for studying how weight edits and unlearning propagate (KnowledgeSmith).

- **[MergeBench: A Benchmark for Merging Domain-Specialized LLMs](https://arxiv.org/abs/2505.10833)** [![NeurIPS 2025 (Datasets and Benchmarks)](https://img.shields.io/badge/NeurIPS_2025_%28Datasets_and_Benchmarks%29-blue?style=flat-square)](https://arxiv.org/abs/2505.10833) [![Code](https://img.shields.io/github/stars/uiuctml/MergeBench?style=flat-square&logo=github&label=Code)](https://github.com/uiuctml/MergeBench)<br>
  <sub>*Yifei He et al.* · 2025-05-16 · 53 citations</sub><br>
  Benchmark for merging domain-specialized LLMs at realistic scale (MergeBench).

- **[A Model Zoo of Vision Transformers](https://arxiv.org/abs/2504.10231)** [![ICLR 2025 Workshop](https://img.shields.io/badge/ICLR_2025_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2504.10231) [![Code](https://img.shields.io/github/stars/ModelZoos/ViTModelZoo?style=flat-square&logo=github&label=Code)](https://github.com/ModelZoos/ViTModelZoo)<br>
  <sub>*Damian Falk et al.* · 2025-04-14 · 8 citations</sub><br>
  A model zoo of vision transformers for weight-space research on modern architectures.

- **[We Should Chart an Atlas of All the World's Models](https://arxiv.org/abs/2503.10633)** [![arXiv](https://img.shields.io/badge/arXiv-2503.10633-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2503.10633) [![Code](https://img.shields.io/github/stars/eliahuhorwitz/Model-Atlas?style=flat-square&logo=github&label=Code)](https://github.com/eliahuhorwitz/Model-Atlas)<br>
  <sub>*Eliahu Horwitz et al.* · 2025-03-13 · 42 citations</sub><br>
  Argues for and begins building an atlas of public models linked by their weight-space lineage.

- **[Implicit-Zoo: A Large-Scale Dataset of Neural Implicit Functions for 2D Images and 3D Scenes](https://arxiv.org/abs/2406.17438)** [![NeurIPS 2024](https://img.shields.io/badge/NeurIPS_2024-blue?style=flat-square)](https://arxiv.org/abs/2406.17438)<br>
  <sub>*Qi Ma et al.* · 2024-06-25 · 14 citations</sub><br>
  A large dataset of neural implicit functions for 2D images and 3D scenes, which serve as weight-space training data (Implicit-Zoo).

- **[FusionBench: A Unified Library and Comprehensive Benchmark for Deep Model Fusion](https://arxiv.org/abs/2406.03280)** [![arXiv](https://img.shields.io/badge/arXiv-2406.03280-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2406.03280) [![Code](https://img.shields.io/github/stars/tanganke/fusion_bench?style=flat-square&logo=github&label=Code)](https://github.com/tanganke/fusion_bench)<br>
  <sub>*Anke Tang et al.* · 2024-06-05 · 18 citations</sub><br>
  A unified benchmark and library for comparing model fusion and merging methods (FusionBench).

- **[Arcee's MergeKit: A Toolkit for Merging Large Language Models](https://arxiv.org/abs/2403.13257)** [![EMNLP 2024 (Industry)](https://img.shields.io/badge/EMNLP_2024_%28Industry%29-blue?style=flat-square)](https://arxiv.org/abs/2403.13257) [![Code](https://img.shields.io/github/stars/arcee-ai/mergekit?style=flat-square&logo=github&label=Code)](https://github.com/arcee-ai/mergekit)<br>
  <sub>*Charles Goddard et al.* · 2024-03-20 · 278 citations</sub><br>
  The standard open-source toolkit for merging LLM weights, implementing task arithmetic, TIES, DARE, SLERP, and layer stacking.

- **[A Comprehensive Study of Knowledge Editing for Large Language Models](https://arxiv.org/abs/2401.01286)** [![arXiv](https://img.shields.io/badge/arXiv-2401.01286-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2401.01286) [![Code](https://img.shields.io/github/stars/zjunlp/EasyEdit?style=flat-square&logo=github&label=Code)](https://github.com/zjunlp/EasyEdit)<br>
  <sub>*Ningyu Zhang et al.* · 2024-01-02 · 203 citations</sub><br>
  Introduces the KnowEdit benchmark and compares editing methods by where in the model they write knowledge.

- **[EasyEdit: An Easy-to-use Knowledge Editing Framework for Large Language Models](https://arxiv.org/abs/2308.07269)** [![ACL 2024 (Demo)](https://img.shields.io/badge/ACL_2024_%28Demo%29-blue?style=flat-square)](https://arxiv.org/abs/2308.07269) [![Code](https://img.shields.io/github/stars/zjunlp/EasyEdit?style=flat-square&logo=github&label=Code)](https://github.com/zjunlp/EasyEdit)<br>
  <sub>*Peng Wang et al.* · 2023-08-14 · 143 citations</sub><br>
  Open-source framework implementing most weight-editing methods behind one interface, widely used for editing experiments (EasyEdit).

- **[Evaluating the Ripple Effects of Knowledge Editing in Language Models](https://arxiv.org/abs/2307.12976)** [![TACL 2024](https://img.shields.io/badge/TACL_2024-blue?style=flat-square)](https://arxiv.org/abs/2307.12976)<br>
  <sub>*Roi Cohen et al.* · 2023-07-24 · 407 citations</sub><br>
  Evaluates whether an edited fact's logical ripple effects are updated too (RippleEdits).

- **[Detecting Edit Failures In Large Language Models: An Improved Specificity Benchmark](https://arxiv.org/abs/2305.17553)** [![Findings of ACL 2023](https://img.shields.io/badge/Findings_of_ACL_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.17553) [![Code](https://img.shields.io/github/stars/apartresearch/specificityplus?style=flat-square&logo=github&label=Code)](https://github.com/apartresearch/specificityplus)<br>
  <sub>*Jason Hoelscher-Obermaier et al.* · 2023-05-27 · 94 citations</sub><br>
  Adds harder specificity tests to CounterFact (CounterFact+), exposing that ROME and MEMIT edits leak into unrelated prompts.

- **[MQuAKE: Assessing Knowledge Editing in Language Models via Multi-Hop Questions](https://arxiv.org/abs/2305.14795)** [![EMNLP 2023](https://img.shields.io/badge/EMNLP_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.14795) [![Code](https://img.shields.io/github/stars/princeton-nlp/MQuAKE?style=flat-square&logo=github&label=Code)](https://github.com/princeton-nlp/MQuAKE)<br>
  <sub>*Zexuan Zhong et al.* · 2023-05-24 · 460 citations</sub><br>
  A multi-hop question benchmark showing that weight-edited models often fail to propagate edited facts to their implications (MQuAKE).

- **[Sparsified Model Zoo Twins: Investigating Populations of Sparsified Neural Network Models](https://arxiv.org/abs/2304.13718)** [![ICLR 2023 Workshop](https://img.shields.io/badge/ICLR_2023_Workshop-blue?style=flat-square)](https://arxiv.org/abs/2304.13718)<br>
  <sub>*Dominik Honegger et al.* · 2023-04-26 · 5 citations</sub><br>
  Pairs dense model zoos with sparsified twins to study how pruning shows up in weight space.

- **[Model Zoos: A Dataset of Diverse Populations of Neural Network Models](https://arxiv.org/abs/2209.14764)** [![NeurIPS 2022](https://img.shields.io/badge/NeurIPS_2022-blue?style=flat-square)](https://arxiv.org/abs/2209.14764) [![Code](https://img.shields.io/github/stars/ModelZoos/ModelZooDataset?style=flat-square&logo=github&label=Code)](https://github.com/ModelZoos/ModelZooDataset)<br>
  <sub>*Konstantin Schürholt et al.* · 2022-09-29 · 66 citations</sub><br>
  Releases structured populations of trained networks as a standard dataset for weight-space learning.

- **[Classifying the classifier: dissecting the weight space of neural networks](https://arxiv.org/abs/2002.05688)** [![ECAI 2020](https://img.shields.io/badge/ECAI_2020-blue?style=flat-square)](https://arxiv.org/abs/2002.05688)<br>
  <sub>*Gabriel Eilertsen et al.* · 2020-02-13 · 90 citations</sub><br>
  Builds a large set of trained classifiers and shows that properties such as training data and hyperparameters can be read from their weights.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="surveys-and-position-papers"></a>
### Surveys and Position Papers (8)

*Overviews of one or more of these areas.*

- **[Position: Weight Space Should Be a First-Class Generative AI Modality](https://arxiv.org/abs/2605.18632)** [![arXiv](https://img.shields.io/badge/arXiv-2605.18632-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.18632)<br>
  <sub>*Zhangyang Wang et al.* · 2026-05-18 · 11 citations</sub><br>
  Position paper arguing that weight space should be treated as a first-class generative modality.

- **[A Survey of Weight Space Learning: Understanding, Representation, and Generation](https://arxiv.org/abs/2603.10090)** [![arXiv](https://img.shields.io/badge/arXiv-2603.10090-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.10090) [![Code](https://img.shields.io/github/stars/Zehong-Wang/Awesome-Weight-Space-Learning?style=flat-square&logo=github&label=Code)](https://github.com/Zehong-Wang/Awesome-Weight-Space-Learning)<br>
  <sub>*Xiaolong Han et al.* · 2026-03-10 · 36 citations</sub><br>
  Survey of weight-space learning organized into understanding, representing, and generating weights.

- **[Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938)** [![arXiv](https://img.shields.io/badge/arXiv-2603.09938-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2603.09938)<br>
  <sub>*Mingyang Song and Mao Zheng* · 2026-03-10 · 7 citations</sub><br>
  Up-to-date survey of model merging for large language models.

- **[Symmetry in Neural Network Parameter Spaces](https://arxiv.org/abs/2506.13018)** [![TMLR](https://img.shields.io/badge/TMLR-blue?style=flat-square)](https://arxiv.org/abs/2506.13018)<br>
  <sub>*Bo Zhao et al.* · 2025-06-16 · 51 citations</sub><br>
  Surveys parameter-space symmetries and their consequences for merging, optimization, and networks that process weights.

- **[Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications and Opportunities](https://arxiv.org/abs/2408.07666)** [![arXiv](https://img.shields.io/badge/arXiv-2408.07666-b31b1b?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2408.07666) [![Code](https://img.shields.io/github/stars/EnnengYang/Awesome-Model-Merging-Methods-Theories-Applications?style=flat-square&logo=github&label=Code)](https://github.com/EnnengYang/Awesome-Model-Merging-Methods-Theories-Applications)<br>
  <sub>*Enneng Yang et al.* · 2024-08-14 · 376 citations</sub><br>
  Comprehensive survey of model merging methods, theory, and applications across LLMs, multimodal models, and other settings.

- **[Knowledge Editing for Large Language Models: A Survey](https://arxiv.org/abs/2310.16218)** [![ACM Computing Surveys](https://img.shields.io/badge/ACM_Computing_Surveys-blue?style=flat-square)](https://arxiv.org/abs/2310.16218)<br>
  <sub>*Song Wang et al.* · 2023-10-24 · 318 citations</sub><br>
  Broad survey of knowledge editing for LLMs, organized by where and how the edit is stored.

- **[A Brief Review of Hypernetworks in Deep Learning](https://arxiv.org/abs/2306.06955)** [![Artificial Intelligence Review 2024](https://img.shields.io/badge/Artificial_Intelligence_Review_2024-blue?style=flat-square)](https://arxiv.org/abs/2306.06955)<br>
  <sub>*Vinod Kumar Chauhan et al.* · 2023-06-12 · 241 citations</sub><br>
  Reviews hypernetworks, the main family of models that write another network's weights.

- **[Editing Large Language Models: Problems, Methods, and Opportunities](https://arxiv.org/abs/2305.13172)** [![EMNLP 2023](https://img.shields.io/badge/EMNLP_2023-blue?style=flat-square)](https://arxiv.org/abs/2305.13172) [![Code](https://img.shields.io/github/stars/zjunlp/EasyEdit?style=flat-square&logo=github&label=Code)](https://github.com/zjunlp/EasyEdit)<br>
  <sub>*Yunzhi Yao et al.* · 2023-05-22 · 555 citations</sub><br>
  Taxonomy and empirical comparison of LLM editing methods, separating parameter-preserving from parameter-modifying approaches.

<p align="right"><a href="#contents">⬆ back to contents</a></p>

<a id="contributing"></a>
## 🤝 Contributing

Contributions are welcome! The list is generated from [`papers.yaml`](papers.yaml): add an entry there, run `python scripts/build_readme.py`, and open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the scope and the entry format. Open pull requests are reviewed by the daily maintenance run.

<a id="star-history"></a>
## ⭐ Star History

<p align="center">
  <a href="https://star-history.com/#eladb3/awesome-weight-space-programming&Date">
    <img src="https://api.star-history.com/svg?repos=eladb3/awesome-weight-space-programming&type=Date" alt="Star history chart" width="600" />
  </a>
</p>

<a id="license"></a>
## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE).

<sub>470 papers. This file is generated from `papers.yaml` by `scripts/build_readme.py`; do not edit it by hand.</sub>
