# LifeOS

LifeOS is a fully local, self-hosted daily tracking dashboard powered by Local AI (**Ollama**). It acts as your private intelligence layer, ingesting your daily telemetry (sleep, steps, calories, money, and workouts) and generating robust, context-aware insights, recommendations, and prioritization tracking.

## ✨ Features
- **Sleek Vanilla Frontend**: A minimal, dependency-free Dark Mode dashboard with fluid animations and responsive modal workflows.
- **FastAPI Backend**: A lightweight, robust Python server that validates inputs natively via Pydantic and coordinates the AI inference layer.
- **Local AI Reasoning**: Powered natively by local `qwen3:8b` via Ollama, ensuring your health and financial data completely bypasses the cloud.
- **Stateful Memory**: Automatically compiles rolling context windows by indexing your last 3 days of outputs directly from persistent markdown logs (`logs/daily.md`).
- **Resilient Parsing**: Guaranteed JSON extraction from the LLM via `re.DOTALL`, coupled with a deterministic fallback handler if the local model crashes, times out, or hallucinates.

---

## 🚀 Setup & Installation

### 1. Prerequisites
- Python 3.9+
- [Ollama](https://ollama.ai) installed locally on your machine.

### 2. Prepare the AI Model
Pull the reasoning model natively using Ollama. (Make sure the Ollama native server is running in the background!)
```bash
ollama pull qwen3:8b
```

### 3. Install Python Dependencies
Open your terminal inside the LifeOS directory and install the required asynchronous routing and extraction packages:
```bash
pip install fastapi uvicorn pydantic requests
```
*(Note: If you have an active Virtual Environment, ensure it is sourced!)*

### 4. Start the Application
Boot up the FastAPI server via Uvicorn. This will automatically serve both your frontend UI Webapp and your AI endpoints simultaneously:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

---

## 📱 Usage
- **Desktop**: Open your browser and navigate to `http://localhost:8000/`.
- **Mobile Network App**: Because the server is bound to `0.0.0.0`, you can access your sleek dashboard natively right from your iOS/Android phone! Simply find your computer's local IP address (e.g. `192.168.1.50`) and load it up on Safari/Chrome on your phone: `http://192.168.1.50:8000/`. 

Once the application is loaded on your selected screen:
1. Fill out your daily telemetry and click the `+ Add` button to dynamically track your gym performance.
2. Hit **Analyze Day**. The dashboard will seamlessly construct a context-aware history block, shoot it to the backend `LifeOSModel`, query `qwen3:8b`, lock the formatting using RegEx, and instantly populate your intelligence action plan directly below!

---

## 📂 Architecture & Files Overview
- `index.html`: The master frontend containing all CSS styling, DOM manipulation, and dynamic modal logic (merged functionality mimicking native iOS apps).
- `main.py`: The routing and validation layer. Includes the `LifeOSModel` class which natively interfaces with the raw Ollama HTTP REST API, parses/validates LLM responses securely, and commits your physical data logs to disk.
- `logs/daily.md`: Your AI generated markdown journal. Used simultaneously as an exportable/human-readable personal history, and as automatic dynamic context injection for the LLM to keep it stateful.
