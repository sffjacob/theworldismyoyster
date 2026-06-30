# 🌟 The World Is My Oyster
**A Vibe-Coded Multi-Agent Spiritual & Financial Counselor**

![Project Banner](/public/images/tarot/theworld.jpeg) *(Replace this with a screenshot of the app)*

## 📖 The Problem
When facing pivotal life decisions—such as career transitions or major investments—people often seek multi-dimensional guidance. However, consulting diverse experts (e.g., Financial Advisors, Astrologers, Tarot Readers) individually is disjointed, time-consuming, and expensive. There is a lack of cohesive synthesis between Eastern metaphysics, Western esoterica, and hard financial strategy.

## 💡 The Solution
*The World Is My Oyster* is an immersive, purely frontend web application that unifies four distinct expert personas into a single advisory council. By entering birth details and drawing from a beautifully animated 78-card Tarot deck, users receive a highly personalized, holistic guidance report that fuses spiritual intuition with real-time mock-market financial strategies.

## 🏗️ Architecture & Multi-Agent System
This project utilizes a **Multi-Agent System** architecture powered by the Gemini API, built directly in React/Vite.

### Core Agentic Components
1. **The Council (Parallel Agents)**: Four specialized personas (*Astrology Expert, Tarot Decoder, Bazi Calculator, Wealth Strategist*) evaluate the user's prompt simultaneously. To bypass strict API rate limits, this was architecturally optimized via **API Batching**, packing all personas into one structured JSON payload.
2. **The Synthesizer (Sequential Pipeline)**: A final overarching agent parses the Council's raw structured output and weaves it into a single, cohesive advisory narrative.
3. **Local Moderator (Security Guardrail)**: A regex-based interception agent that scans the user's input for PII (SSN, Credit Cards). If triggered, the workflow is aborted before the LLM is invoked, ensuring robust privacy.
4. **Tool Calling (MCP Concept)**: The Wealth Agent breaks out of generation to query an external mock tool (`get_market_sector_trends`) to fetch bullish/bearish five-element market indicators, injecting external data into its reasoning.

```mermaid
graph TD
    A[User Input + Tarot Draw] --> B{Local Moderator}
    B -- PII Detected --> C[Block & Alert]
    B -- Safe --> D[The Council Batch Request]
    D --> E(Astrology Agent)
    D --> F(Tarot Agent)
    D --> G(Bazi Agent)
    D --> H(Wealth Agent)
    H -- Tool Call --> I[get_market_sector_trends]
    I --> H
    E & F & G & H --> J[Structured JSON Output]
    J --> K(Synthesizer Agent)
    K --> L[Final Holistic Report]
```

## 🛠️ Instructions for Setup
Because this is a **zero-backend, highly deployable static frontend**, setup is incredibly simple.

1. **Clone the repository**:
   ```bash
   git clone [your-repo-link]
   cd kura-sushi
   ```
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. **Configure API Key**:
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   VITE_GEMINI_API_KEY=your_actual_api_key_here
   ```
4. **Run Locally**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` to interact with the application!

## ✨ Project Journey & Vibe Coding
This application was entirely vibe-coded via pair-programming with the **Antigravity agent**. 
During development, we faced two major hurdles:
1. **API Quota Exhaustion (429 Errors)**: The original architecture made 5 sequential LLM calls, which instantly triggered rate limits. I worked with Antigravity to implement an exponential backoff wrapper and refactored the 4 experts into a single JSON batch call.
2. **UI Overflow**: Rendering a 78-card Tarot fan spread caused massive horizontal overflow. Instead of basic CSS, Antigravity and I wrote a dynamic, screen-responsive parabolic curve calculation (`calc`) to fan the cards beautifully across any viewport without breaking the bounds.
