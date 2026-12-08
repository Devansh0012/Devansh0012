<h1 align="center">Devansh Dubey</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?size=18&duration=3200&pause=800&center=true&vCenter=true&width=520&lines=Backend+Engineer;Systems+%26+Infrastructure;AI+Infrastructure;Simple+things%2C+done+well." alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.devanshdubey.com/">Portfolio</a> •
  <a href="mailto:devanshdubey0012@gmail.com">Email</a> •
  <a href="https://x.com/Big_Odev">X</a> •
  <a href="https://www.linkedin.com/in/devanshdubey1/">LinkedIn</a>
</p>

---

### About

I spend most of my time learning about systems and figuring out why something that *should* work… doesn’t.

I’m a software engineer at **Palo Alto Networks**, working on AI gateways, MCP infrastructure, and the bugs that only show up in production.

I enjoy:
- tracing bugs across layers until they stop hiding  
- making systems a little more predictable than they were yesterday  
- removing unnecessary complexity (and occasionally adding the right kind)

---

### What happens when 60,000 webhooks arrive in under three minutes?

At Docxster, one slow task could hold up everyone in a shared queue. Splitting work by tenant kept one customer’s burst from clogging the whole pipeline. When workers fell behind, the gateway accepted less work instead of piling on retries.

```mermaid
flowchart TD
    A["Webhook burst"] --> B["Gateway: limit intake"]
    B --> C["Route by tenant"]
    C --> D["Per-tenant priority queues"]
    D --> E["Workers"]
    E -.->|Signal when overloaded| B
```

[Read the queue redesign](https://www.devanshdubey.com/blog/resilient-queues) · [See how I built the file upload API](https://www.devanshdubey.com/blog/docxster-drive-architecture)

---

### Selected work

- **Eddie** *(private)*: a local voice assistant for macOS, inspired by JARVIS/FRIDAY. A Node.js agent with a native Swift layer for speech and audio, interruptible by voice, and integrated with Calendar, Reminders, Contacts and confirmed iMessage/WhatsApp sends. It answers in English and Hinglish, and reaches the iPhone through Siri Shortcuts over Tailscale.
- **[Braventex](https://github.com/Devansh0012/social-app)**: a student-only community and collaboration platform with communities, a feed, study rooms and realtime notifications. Built as a modular monolith on Fastify + Mercurius (GraphQL), Prisma/PostgreSQL and WebSockets, with a Next.js 15 frontend.
- **[violence-detection](https://github.com/Devansh0012/violence-detection)**: real-time violence detection on RTSP/webcam streams. A PyTorch MobileNetV2 classifier with Faster R-CNN and MediaPipe for people and pose, served over FastAPI WebSockets, with detections stored in MongoDB and clips uploaded to S3.
- **[devansh-portfolio](https://github.com/Devansh0012/devansh-portfolio)**: [devanshdubey.com](https://www.devanshdubey.com/), built on Next.js with an MDX blog, RSS and email subscriptions, and interactive demos running C++ kernels compiled to WebAssembly.

---

### Stack
`Python` · `TypeScript` · `Go` · `Node.js` · `Fastify` · `Django`  
`GraphQL` · `Kubernetes` · `Docker` · `Azure`  
`PostgreSQL` · `MongoDB`
