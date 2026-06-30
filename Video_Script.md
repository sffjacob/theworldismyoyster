# Video Demonstration Script: The World Is My Oyster
**Target Length**: 3 - 4 Minutes
**Language**: English
**Tone**: Professional, mystical, yet highly technical.

---

## 🎬 Section 1: Introduction & The Problem (0:00 - 0:45)
**[Visual]**: Start with your face on camera, then transition to screen recording showing the landing page of the application (`localhost:5173`). Do NOT type anything yet.

**[Audio / Script]**:
"Hello everyone. Welcome to 'The World Is My Oyster'—a project built for the Kaggle Intensive Vibe Coding Capstone. I chose the **Freestyle/ Concierge Agents** track. 

This project is to solve a simple but profound problem. When facing major life decisions—like career changes or investments—people often seek diverse perspectives. They consult financial advisors, astrologers, or tarot readers. But doing this individually is disconnected and expensive. 

I asked myself: *Why not use a Multi-Agent System to combine all these distinct expert personas into a single, unified advisory council?* This is why an agent-based approach was absolutely necessary—a single LLM prompt couldn't simultaneously emulate deep Eastern Bazi calculations, Western Astrology, and real-time Wealth Strategy without diluting the expertise."

---

## 🎬 Section 2: Demonstrating Security & Guardrails (0:45 - 1:15)
**[Visual]**: Type a prompt into the input box that includes a fake Social Security Number or Credit Card number (e.g., "Will I be rich? My SSN is 123-45-6789"). Hit submit. Show the UI rejecting it.

**[Audio / Script]**:
"Before any agents even start thinking, security comes first. I implemented a **Local Moderator Agent**. When I type sensitive PII—like a Social Security Number—the Local Moderator intercepts the prompt using regex guardrails and blocks it from ever hitting the Gemini API. This ensures strict privacy and safety."

---

## 🎬 Section 3: The Multi-Agent Workflow & Tool Calling (1:15 - 2:30)
**[Visual]**: Clear the input, type a normal question: "Should I switch my career to AI tech this year?" Enter your birth details, draw 3 Tarot cards from the beautiful fan spread, and hit 'Submit'. 
Scroll down to show the "Multi-Agent Collaboration Workspace" status monitor.

**[Audio / Script]**:
"Now let's ask a real question and draw 3 Tarot cards. The UI is completely custom-built for an immersive, mystical vibe.

Once submitted, you'll see our **Multi-Agent System** kicking in. Behind the scenes, the architecture orchestrates four distinct expert agents—Astrology, Tarot, Bazi, and Wealth. 

To optimize for the strict Free-Tier API rate limits, I engineered an **API Batching** approach. The experts process their data in parallel within a single optimized payload. 

Notice the Wealth Agent. It uses **Tool Calling** to query mock real-time market sector trends, fetching bullish or bearish indicators based on the Five Elements before writing its financial advice. 

Finally, a **Synthesizer Agent** takes the structured JSON outputs from all four experts and weaves them into one cohesive, human-readable report."

---

## 🎬 Section 4: Vibe Coding with Antigravity (2:30 - 3:15)
**[Visual]**: Scroll through the beautifully generated final report. Highlight the Tarot cards, the Bazi progress bars, and the dark-mode glassmorphism UI.

**[Audio / Script]**:
"This entire project was heavily **Vibe Coded** via pair-programming with the **Antigravity agent**. 

I utilized Antigravity not just to write the React codebase, but to iteratively solve complex architectural bottlenecks. When I hit `429 Quota Exceeded` errors, Antigravity helped me implement an exponential backoff wrapper. When the 78-card Tarot spread overflowed the screen, we collaborated to write the responsive CSS parabolic curve math to fan the cards perfectly across the viewport."

---

## 🎬 Section 5: Deployability & Conclusion (3:15 - 3:45)
**[Visual]**: Show the code editor (VS Code) briefly, pointing to `package.json` and the `.env` setup.

**[Audio / Script]**:
"Lastly, let's talk about **Deployability**. This application is designed as a purely static Frontend using React and Vite. It communicates directly with the Gemini API. 

This means it requires absolutely zero backend servers or Google Cloud infrastructure. It can be deployed instantaneously and for free to platforms like Vercel or Netlify. However, to keep my private API keys secure for this submission, I am demonstrating it locally.

Thank you for watching, and I hope you enjoy 'The World Is My Oyster'."
