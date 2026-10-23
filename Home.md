**Welcome to the Spectrum Wiki 🌌**

Welcome to the official documentation for **Spectrum**, an AI-native code editor built around free and local models. Run models entirely in the browser via WebGPU, use your local Ollama setup, or fall back to free cloud endpoints — all while keeping full control of your workflow.

> Spectrum is currently in public beta (v0.1). Core editing and AI workflows are solid; deeper filesystem, terminal, and indexing features are on the roadmap.

### 🚀 Quick Start & Setup

**1. Web Development (recommended)**
```bash
git clone https://github.com/pigeonthroat-hash/Spectrum.git
cd Spectrum
npm install
npm run dev
```
Open → [http://localhost:5173](http://localhost:5173)

**2. Electron Desktop App** (native filesystem access)
```bash
npm run electron:dev
```

**3. Optional: Cloud Projects (Supabase)**
```bash
cp .env.example .env.local
# Add VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY
```

**Live demo (no install):**  
[https://pigeonthroat-hash.github.io/Spectrum/](https://pigeonthroat-hash.github.io/Spectrum/)

---

### 🧠 Core AI Modes

| Mode   | Behavior |
|--------|----------|
| **Agent** | Full tool-using agent that can explore, create, and modify project files (with reviewable diffs) |
| **Plan**  | Generates a clean numbered architecture/plan — never touches code |
| **Debug** | Pinpoints likely root causes and suggests minimal, surgical fixes |
| **Ask**   | Pure Q&A chat that never proposes or edits files |

---

### 🛠️ Supported Model Providers (Free-first)

| Provider              | Models                                      | Notes |
|-----------------------|---------------------------------------------|-------|
| **Browser (WebLLM)**  | Llama 3.2 1B/3B, Phi-3.5 mini, Gemma 4 E4B (experimental) | 100% in-browser via WebGPU, cached after first download |
| **Ollama**            | Gemma 2/4 (E2B–31B), Qwen2.5-Coder 7B, DeepSeek Coder V2 16B + any you pull | Fully local & private |
| **Groq**              | GPT-OSS 20B / 120B                          | Extremely fast cloud inference (free API key) |
| **OpenRouter**        | All currently free models                   | Live-fetched list of $0 models only |

Default model on first launch: **Llama 3.2 3B** (browser).

---

### 💬 Community & Collaboration

We want high-quality AI coding tools to stay accessible to everyone.

- 💡 **Got an idea?** Share feature requests in [Discussions](https://github.com/pigeonthroat-hash/Spectrum/discussions)
- 🐛 **Found a bug?** Open an issue with steps to reproduce
- 🤝 **Want to contribute?** Check the [Contributing guidelines](https://github.com/pigeonthroat-hash/Spectrum#contributing) and open a Pull Request

---

### 📖 Navigation & Deep Dives

- [Architecture Overview](./Architecture) — `src/` layout, state management, and agent system
- [Agent Tools Directory](./Agent-Tools) — `edit_file`, `read_file`, Pyodide, and the full tool set
- [Keyboard Shortcuts](./Keyboard-Shortcuts) — workspace keybindings
- [Model Providers](./Model-Providers) — detailed setup for WebLLM, Ollama, Groq & OpenRouter

---

**Built with ❤️ for free and open AI coding tools.**  
*Run models on your machine. Own your workflow.*