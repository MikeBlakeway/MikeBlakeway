# Mike Blakeway

Senior engineer building production AI systems. Currently at [Aiphoria](https://aiphoria.co.uk), working on AI voice analytics infrastructure — orchestration layers, LLM pipelines, and real-time audio processing under PCI DSS constraints.

Outside of work I build and ship personal AI projects: a platform for preserving someone's voice and personality for future generations, a multi-modal inference worker running six generation modalities on a single RunPod endpoint, and a full-stack ComfyUI workflow runner with automatic field inference and model preflight.

10+ years of full-stack engineering. The last couple have been mostly AI.

---

## Projects

**[Digital Legacy](https://github.com/MikeBlakeway/digital-legacy)** — Self-hosted AI persona platform. Guided interview system, RAG memory pipeline over pgvector, Llama 3.1 fine-tuned with per-persona LoRA adapters, zero-shot voice cloning via XTTS v2. Next.js · Supabase · Modal · Python.

**[Multi-Modal Worker](https://github.com/MikeBlakeway/multi-modal-worker)** — Production RunPod serverless worker. Six modalities from one endpoint (FLUX.1, AnimateDiff, LTX-Video, ControlNet, inpainting, camera control), intelligent GPU memory management, 95%+ test coverage, published to ghcr.io. Python · Docker · vLLM.

**[Media Labs](https://github.com/MikeBlakeway/media-labs)** — Next.js frontend for running ComfyUI workflows on RunPod. Automatic field inference from workflow JSON, model preflight checks against the network volume, real-time async progress tracking, 21-hook architecture. Next.js 15 · React 19 · TypeScript · Zod.

**[Tribes](https://github.com/MikeBlakeway/tribes)** — Social platform concept where users are positioned in emergent multi-dimensional ideological space based on behaviour. pnpm monorepo, pgvector ML scoring, BullMQ event queues, safety detection pipeline. Next.js · Fastify · PostgreSQL · Redis.

**[react-flocc-simulations](https://github.com/MikeBlakeway/react-flocc-simulations)** — Two agent-based simulations in React: a spatial predator-prey model with sensor-radius wolf perception, and an implementation of Axelrod's political tribute model with alliance graph traversal. An exploration of emergent behaviour from local rules — the same idea that underlies modern agentic AI.

---

## Stack

```
AI/ML     LLM orchestration · RAG · pgvector · LoRA fine-tuning · Modal · RunPod · vLLM
          FLUX.1 · AnimateDiff · LTX-Video · XTTS v2 · faster-whisper · TensorFlow

Frontend  React · Next.js App Router · TypeScript · Tailwind · Redux · GraphQL

Backend   Node.js · Fastify · Python · C# · BullMQ · Redis · SQL · MongoDB

Platform  Supabase · Docker · GCP · Vercel · CI/CD · ISO 27001 · PCI DSS 4.0
```

---

[LinkedIn](https://www.linkedin.com/in/michaelblakeway) · Manchester, UK
