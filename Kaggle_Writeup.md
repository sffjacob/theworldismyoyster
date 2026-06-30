## Title: The World Is My Oyster
**Subtitle**: A vibe-coded, multi-agent concierge synthesizing Astrology, Tarot, Bazi, and Wealth insights.

### 1. The Problem
When navigating pivotal life transitions or making complex decisions, people often seek diverse perspectives. They might consult a financial planner for market strategy, a Tarot reader for subconscious clarity, or an astrologer for timing. However, consulting multiple experts is disconnected, expensive, and time-consuming. Crucially, there is no cohesive way to synthesize hard financial advice with Eastern metaphysics and Western esoterica. A single language model prompt attempting to play all these roles simultaneously usually dilutes the expertise, resulting in generic advice.

### 2. The Solution
*The World Is My Oyster* is a highly personalized Concierge Agent application that unifies four distinct expert personas into a single advisory council. 
The user inputs their query along with birth details and draws from an interactive, 78-card Tarot deck. The system's Multi-Agent architecture processes this data in parallel, fetching mock real-time market data, and then distills the combined wisdom into a single, beautifully formatted, actionable report. 

### 3. Architecture & Key Concepts
The application is built as a highly deployable static frontend (React/Vite) interacting directly with the Gemini API. It demonstrates several core concepts:

- **Agent / Multi-Agent System (ADK)**: The application orchestrates a master "Council" consisting of four personas (*Astrology, Tarot, Bazi, Wealth*). To overcome strict free-tier API rate limits, the architecture utilizes **API Batching**, packing the four agents into a single structured JSON request. A secondary **Synthesizer Agent** then acts as the pipeline's final stage, processing the raw JSON from the Council to formulate the final human-readable response.
- **Security Guardrails**: Before invoking the LLM, the architecture routes the user prompt through a regex-based **Local Moderator Agent**. If Personally Identifiable Information (like SSNs or Credit Cards) is detected, the process is intercepted and blocked entirely.
- **Tool Calling (MCP Server concept)**: During its evaluation, the Wealth Agent utilizes function calling to query an external tool (`get_market_sector_trends`) to retrieve bullish/bearish indicators for the Five Elements before completing its financial reasoning.

### 4. The Project Journey & Vibe Coding
This project was an intensive exercise in "Vibe Coding," built via pair-programming with the **Antigravity agent**. 
The journey involved overcoming two major technical bottlenecks:
1. **API Rate Limiting (429 Errors)**: Early iterations made five sequential calls to Gemini, instantly exhausting the free-tier quota. I collaborated with Antigravity to write a custom exponential backoff wrapper and successfully refactored the agents into a single batched council payload.
2. **UI & Aesthetic Challenges**: To create a mystical user experience, we implemented a 78-card interactive Tarot deck. Initially, the dynamic fan spread caused massive horizontal overflow. Instead of using basic CSS, I vibe-coded a responsive parabolic curve calculation with Antigravity to ensure the cards fanned perfectly across any viewport.

The end result is an immersive, multi-agent workspace that delivers profound, multi-dimensional guidance while remaining completely free and instantly deployable.
