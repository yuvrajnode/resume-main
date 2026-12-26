# Yuvraj Singh

**Software Development Engineer at Innovativus Technologies**  
Rishikesh, Uttarakhand, India

[LinkedIn](https://www.linkedin.com/in/yuvrajnode/) · [GitHub](https://github.com/yuvrajnode) · [Email](mailto:yuvrajsingh9027249999@gmail.com)

## Engineering experience

**Innovativus Technologies, Delhi**  
Software Development Engineer since July 2026, after a March–June 2026 internship.

- Built a Twilio assistant that cut average call handling time by **55%**. It handles inbound and outbound calls and turns spoken questions into spoken answers in real time.
- Led work on voice conversations grounded in a knowledge base using retrieval-augmented generation (RAG). Integrated F5-TTS and Supertonic for speech synthesis.
- During my internship, I automated reporting across **7+ vendor sources** with Python and LLM summaries, reducing manual work by **40%**. I also halved release time with Docker and GitHub Actions.

**Independent web development**  
I’ve built sites for five clients, including a storefront with inventory and order management for [Luxi Paris](https://luxiparis.com/) and a publishing dashboard for [April Marie](https://itsaprilmarie.com/).

## Code samples

### [AI Coding Agent](https://github.com/yuvrajnode/Autonomous-AI-Coding-Agent)

How can a developer check what an agent actually did? I built a Python and LangGraph agent with 14 tools, a FastAPI interface and a trace of each step. The [retriever](https://github.com/yuvrajnode/Autonomous-AI-Coding-Agent/blob/main/agent/rag/retriever.py) combines pgvector similarity with PostgreSQL full-text search. The [graders](https://github.com/yuvrajnode/Autonomous-AI-Coding-Agent/blob/main/evals/graders.py) check the workspace against claims in the final answer. The repository includes a scripted offline demo.

### [Nexus](https://github.com/yuvrajnode/exchange) · [Live demo](https://exchange-ruby-iota.vercel.app/)

What happens to the order book when a connection drops or the user switches markets? The TypeScript client shares subscriptions, reconnects with backoff and [tests how messages reach each listener](https://github.com/yuvrajnode/exchange/blob/main/test/SignalingManager.test.ts). A [fresh REST snapshot every 20 seconds](https://github.com/yuvrajnode/exchange/blob/main/app/utils/useOrderBook.ts) limits drift between updates. Market data is live and orders are simulated.

### [LLM Fine-Tuning and Evaluation](https://github.com/yuvrajnode/LLM-Fine-Tuning-Evaluation-Pipeline)

Which checkpoint should a developer use? I built a LoRA fine-tuning pipeline with optional DPO or IPO preference optimization. The [evaluation harness](https://github.com/yuvrajnode/LLM-Fine-Tuning-Evaluation-Pipeline/blob/main/llmft/eval/harness.py) compares each checkpoint with the base model on the same prompts and decoding settings. A dashboard shows metric changes and individual answers.

## Open source

**10 accepted fixes across five projects** — eight merged pull requests and two patches committed by FreeBSD maintainers.

| Project | What I fixed |
| --- | --- |
| Hugging Face Transformers | Weight initialization for [Pix2Struct](https://github.com/huggingface/transformers/pull/47558) and [Phi-4 Multimodal](https://github.com/huggingface/transformers/pull/47509) |
| Supabase Studio | [Cron jobs with no explicit HTTP timeout](https://github.com/supabase/supabase/pull/51385) failed validation on save |
| FreeBSD | A [callback crash](https://github.com/freebsd/freebsd-src/commit/fc3e8434a61f372b4d6ec6bd8910ac8cd54b9b37) and [argument validation](https://github.com/freebsd/freebsd-src/commit/1c2263b683977ebab3d9a6448268ad810ceeec70) in libusb |
| Fish Speech | [Audio loading](https://github.com/fishaudio/fish-speech/pull/1318), [reference validation](https://github.com/fishaudio/fish-speech/pull/1319) and [recursive file listing](https://github.com/fishaudio/fish-speech/pull/1317) |
| SafeDep vet | [Scan error handling](https://github.com/safedep/vet/pull/757) and [npm registry matching](https://github.com/safedep/vet/pull/760) |

## Education

**Vellore Institute of Technology, Bhopal**  
B.Tech in Computer Science and Engineering, 2026. CGPA 8.42/10.
