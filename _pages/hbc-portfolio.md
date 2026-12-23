---
layout: page
permalink: /hbc-portfolio/
title: "Research portfolio: Multi-Agent Systems for Human-Building Coordination"
description: Ehsan Barkhordar, application for TU Delft job 4169
nav: false
sitemap: false
noindex: true
_styles: >
  .post article table { display: table; width: 100%; margin: 1rem 0 2rem; font-size: 0.92rem; }
  .post article th, .post article td { padding: 0.55rem 0.7rem; vertical-align: top; border-bottom: 1px solid var(--global-divider-color); }
  .post article th { text-align: left; border-bottom-width: 2px; }
  @media (max-width: 640px) {
    .post article table { font-size: 0.82rem; }
    .post article th, .post article td { padding: 0.45rem 0.3rem; overflow-wrap: break-word; }
  }
---

## Profile

- **Master's degree:** M.Sc. in Computer Science and Engineering (thesis, taught in English), CGPA 3.81/4.00
- **University:** Koç University, Istanbul, Turkey, February 2026
- **Thesis:** _Detecting Bias Toward/Against Studied Languages in Natural Language Processing Peer Reviews_
- **Earlier degrees:** M.Sc. and B.Sc. in Computer Science, Amirkabir University of Technology, Tehran
- **Earliest starting date:** April 2027, once the residence permit is issued

## Motivation

I have worked on two halves of this project, but never on both at once. In 2022 I built energy forecasting models on more than 1,000 live sensor streams from ten buildings, and dashboards for the people who managed them. Later I built LLM agents that act through software tools. The forecasts said what a building would do. They could not ask an occupant anything, or give a reason for a proposal.

That missing step is why I am applying. My research since then has been about when a language model's judgement can be trusted. In one study, models seemed to recognise their own code, but the effect disappeared once I removed the style. A building agent can fail in the same way: the reason it gives for lowering the heating may sound right and still not be what drove the decision. In a building this can be tested, because the data the agent used is recorded and can be changed. I would like to work on agents whose proposals pass that kind of test, and that know when to ask instead of act.

## Technical skills

| Language, framework, or tool                                    | Past project                                                                                                           | Evidence                                                                                                                                                                              |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Python                                                          | All projects below; also merged fixes in open-source libraries such as Hugging Face Datasets and DeepSpeed             | [Datasets](https://github.com/huggingface/datasets/pull/8569), [DeepSpeed](https://github.com/deepspeedai/DeepSpeed/pull/8389)                                                        |
| PyTorch, Hugging Face Transformers                              | Fine-tuned BERT classifiers for hate speech in Turkish and Arabic tweets (CASE 2024 shared task, second place)         | [Paper](https://aclanthology.org/2024.case-1.30), [code](https://github.com/ebarkhordar/hate-speech-detection-in-turkish-tweets)                                                      |
| LLM tool calling, LangChain                                     | Enlighter, an agent that answers analytics questions through 83 API endpoints                                          | Company code; public example: [Clera](https://github.com/ebarkhordar/clera)                                                                                                           |
| Agent frameworks (CAMEL, RAGFlow, Strands)                      | Fixed errors in tool calls, scheduling and message history                                                             | [CAMEL](https://github.com/camel-ai/camel/pull/4187), [RAGFlow](https://github.com/infiniflow/ragflow/pull/19282), [Strands](https://github.com/strands-agents/harness-sdk/pull/4154) |
| Time-series models (LSTM encoder-decoder, dynamic time warping) | Clustering bank customers by their behaviour over time                                                                 | [Paper](https://arxiv.org/abs/2110.11769), [code](https://github.com/ebarkhordar/clustering-of-bank-customers)                                                                        |
| scikit-learn                                                    | Detecting fake profiles that manipulate a recommender system; a classifier that names the model behind a piece of code | [Recommender](https://github.com/ebarkhordar/shilling-attack-detection-for-recommender-systems), [llm-collusion](https://github.com/ebarkhordar/llm-collusion)                        |
| FastAPI, ClickHouse, Docker, GitHub Actions                     | Back end, tests and deployment of a consumer-analytics platform, as technical lead                                     | Company code; public example with tests and Docker: [Clera](https://github.com/ebarkhordar/clera)                                                                                     |

## Experience and fit

| Requirement or research activity (and why it is needed)                                                                          | Experience and contribution                                                                                                            | Evidence                                                                               |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Predictive models on building data.** Agents need forecasts they can reason about, from sensors that are noisy and incomplete. | At Pishro Net Energy I built energy forecasting models on 1,000+ live sensor streams in ten buildings. Forecasting error fell by 21%.  | Company code; described in my CV                                                       |
| **Agents that act through existing systems.** Heating, cooling and lighting each have their own interface.                       | I built an LLM agent that chooses among 83 API endpoints to answer a user's question, and led the technical side of the product.       | Company code; described in my CV                                                       |
| **Several agents sharing information.** An agent that reads another agent's output too early decides on missing data.            | I found and fixed this error in RAGFlow, where a node ran together with the node it depended on.                                       | [Merged fix](https://github.com/infiniflow/ragflow/pull/19282)                         |
| **Reasoning with occupants.** People have different preferences, and an agent should not guess them.                             | I built Clera, an agent that keeps a profile per contact and chooses to reply, stay silent, or hand the decision to its owner.         | [Code and demo](https://github.com/ebarkhordar/clera)                                  |
| **Checking agents and their explanations.** A proposal is only traceable if the stated reason is the real one.                   | I showed that apparent self-recognition in language models came from code style: one model's accuracy fell from 82% to 45% without it. | [Code and data](https://github.com/ebarkhordar/llm-collusion)                          |
| **Experiments with people as the reference.** Usefulness has to be judged by occupants, not by the model.                        | For my thesis I built a human-labelled dataset with my co-authors and tested six LLMs against it before using one on 15,645 reviews.   | [Paper](https://arxiv.org/abs/2604.07119), [code](https://github.com/GGLAB-KU/LOBSTER) |
| **Simulation.** Ideas should be tested in a model before they reach a real building.                                             | I ran a simple simulation of how a rumour spreads on a real network of about 24,000 accounts.                                          | Private project code; can be discussed                                                 |
| **Reinforcement learning, knowledge graphs, physics-based building models, structural sensing.** All are named in the project.   | No research experience yet. I would learn these first, starting with the building models.                                              | None                                                                                   |

## Selected work and code

| Project or publication                                                                | Individual contribution                                                                                                        | Link to work or code                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Are Non-English Papers Reviewed Fairly? (EMNLP 2026, main conference)                 | First author. I defined the bias, wrote the annotation guidelines with my co-authors, built the detector and ran the analysis. | [Paper](https://arxiv.org/abs/2604.07119), [code](https://github.com/GGLAB-KU/LOBSTER)                                                                                                                                                                        |
| Style, Not Self: can language models recognise their own code? (paper in preparation) | I designed the tasks and built all of it: data generation, evaluation, classifiers and analysis.                               | [Code and data](https://github.com/ebarkhordar/llm-collusion)                                                                                                                                                                                                 |
| Clera, an AI secretary with rules for when to act                                     | I designed and wrote it: decision rules, memory per contact, tests and a demo that runs without an account.                    | [Code](https://github.com/ebarkhordar/clera)                                                                                                                                                                                                                  |
| Fixes in open-source agent software                                                   | I reproduced each error, found its cause and wrote the fix with tests.                                                         | [CAMEL](https://github.com/camel-ai/camel/pull/4187), [RAGFlow](https://github.com/infiniflow/ragflow/pull/19282), [Strands](https://github.com/strands-agents/harness-sdk/pull/4154), [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4529) |
| Predicting vote preference from social media data (ACM WebSci 2024)                   | First author. I tested whether language models given a person's posts can predict their vote.                                  | [Paper](https://dl.acm.org/doi/10.1145/3630744.3659831), [code](https://github.com/ebarkhordar/voter-behavior-prediction-LLM)                                                                                                                                 |
| Energy forecasting for ten buildings (Pishro Net Energy, 2022 to 2023)                | I built the forecasting models and dashboards for facility managers. The code belongs to the company.                          | Described in my CV; public time-series example: [code](https://github.com/ebarkhordar/clustering-of-bank-customers)                                                                                                                                           |
