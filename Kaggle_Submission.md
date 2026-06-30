# Title: The World Is My Oyster – A Multi-Agent Spiritual & Financial Counselor
**Subtitle**: An intensive vibe-coded mystical portal utilizing parallel agent orchestration, tool-calling, and robust security guardrails to synthesize Astrology, Tarot, Bazi, and Wealth insights.

## 1. Selected Track
**Freestyle / Concierge Agents**
*The World Is My Oyster* acts as a highly personalized, holistic spiritual and financial concierge. It fuses traditional Eastern metaphysics (Bazi/Four Pillars) and Western esoterica (Astrology, Tarot) with real-time financial market mock-analysis to provide users with multi-dimensional life guidance.

## 2. Project Overview & The "Wow" Factor
### The Problem It Solves
People often seek guidance during pivotal life transitions. However, consulting multiple experts (astrologers, tarot readers, financial advisors) is disjointed and expensive. This project solves that by unifying **four distinct expert personas** into a single, cohesive advisory council. 

### The "Wow" Factor
This project is deeply rooted in **Vibe Coding**. The UI is stunningly immersive, featuring:
- A beautifully animated, interactive 78-card Tarot deck with a dynamic, screen-responsive fan spread.
- Interactive, multi-agent workspace monitoring where users can watch the agents' "Reasoning" states, complete with pulse animations and progress tracking.
- Immersive dark-mode glassmorphism and mystical visual aesthetics that completely transform the traditional web-app feel.

## 3. Core Course Concepts Demonstrated
This project successfully applies **4 of the 6 key concepts** covered in the course (surpassing the minimum requirement of 3):

### Concept 1: Agent / Multi-agent system (Demonstrated in Code)
The system architecture delegates tasks to specialized AI agents. 
- **The Council**: A master LLM call simulates a parallel council of four distinct experts: *ZodiacExpert*, *TarotExpert*, *BaziExpert*, and *WealthExpert*. 
- **The Synthesizer**: A second independent agent ingests the raw, structured JSON output from the Council to generate a final, unified human-readable guidance report, demonstrating sequential multi-agent pipelines.
*(Optimization Note: To survive Free-Tier API Rate Limits, the architecture was intelligently refactored using **API Batching**, packing multiple agent personas into a single optimized payload without losing individual agentic voices).*

### Concept 2: Security Features (Demonstrated in Code)
Before the LLMs are even invoked, the user's prompt is routed through a **Local Moderator Agent**. This uses robust RegEx filtering to scan for sensitive PII (Social Security Numbers, Credit Cards, Emails, Phone numbers). If PII is detected, the workflow is intercepted and blocked entirely.

### Concept 3: Antigravity (Demonstrated in Video)
The entire project was built via pair-programming with the **Antigravity** agent. In the video demonstration, I will showcase how Antigravity was utilized to overcome complex API rate-limit bottlenecks, write the custom CSS for the responsive Tarot card fan spread, and successfully implement local fallback resilience.

### Concept 4: Deployability (Demonstrated in Video)
The architecture was intentionally designed as a purely static Frontend (React + Vite) that communicates directly with the Gemini API. This allows for instantaneous, zero-cost deployability to platforms like Vercel or Netlify without requiring a backend server or Google Cloud instances.

## 4. Resilience and Error Handling
The application features a custom `callWithRetry` exponential backoff wrapper. By intelligently parsing Google AI Studio's `429 Quota Exceeded` errors, the system calculates precise sleep delays to smoothly navigate strict API limit throttles.

## 5. Submission Links
- **Public Codebase (GitHub)**: [Insert GitHub Repo Link Here]
- **Video Demonstration**: [Insert YouTube/Loom Video Link Here]
- *(Optional)* **Live Demo**: [Insert Vercel Link Here - Note: Not required if shown in video]

---
*Created for the AI Agents: Intensive Vibe Coding Capstone Project on Kaggle.*
