# 🎙️ Autonomous Multi-Agent AI Interview Coach

An intelligent, context-aware mock interview simulator built with FastAPI, Vanilla JavaScript, and OpenRouter. This application features a dynamic three-agent AI pipeline and a native voice user interface (VUI) to help candidates practice for technical and behavioral interviews.

## ✨ Features
* **Three-Agent AI Brain**: Utilizes a Researcher, Interviewer, and Evaluator agent pipeline to generate context-aware questions and follow-ups.
* **Native Voice UI**: Zero-dependency, two-way voice interaction using the browser-native Web Speech API (Speech-to-Text and Text-to-Speech).
* **Millisecond Latency**: Built on asynchronous `httpx` and premium LLMs (like Gemini 2.5 Flash via OpenRouter) for instant conversational responses.
* **Automated Scorecards**: Generates a detailed JSON competency matrix and a downloadable PDF report at the end of the session.
* **Privacy-First**: No databases. All transcript data is handled securely in-memory and cleared when the session ends.

## 🏗️ System Architecture
1. **Frontend**: Lightweight static HTML/JS/CSS.
2. **Backend**: FastAPI state engine managing asynchronous user sessions.
3. **LLM Routing**: OpenRouter API integration.

## 🚀 Installation & Setup

**1. Clone the repository**
\`\`\`bash
git clone https://github.com/YOUR_USERNAME/ai-interview-coach.git
cd ai-interview-coach
\`\`\`

**2. Create a virtual environment and install dependencies**
\`\`\`bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
\`\`\`

**3. Set up environment variables**
Create a `.env` file in the root directory and add your OpenRouter API key:
\`\`\`env
OPENROUTER_API_KEY=your_api_key_here
\`\`\`

**4. Run the application**
\`\`\`bash
uvicorn backend.main:app --reload --port 8002
\`\`\`
Open your browser and navigate to `http://localhost:8002` (or simply open the `interview-prep-agent.html` file in your browser if running locally).
