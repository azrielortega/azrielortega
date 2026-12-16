<h1 align="center">Hi, I'm Matthew 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1200&center=true&vCenter=true&width=650&lines=I+build+AI+agents+that+actually+finish+the+job;Ex-Samsung+engineer+%E2%86%92+AI+Engineer;MSc+Data+Science+%40+Milano-Bicocca+%F0%9F%87%AE%F0%9F%87%B9;Currently+caching+my+way+to+lower+API+bills+%F0%9F%92%B8" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://matthewortega.dev"><img src="https://img.shields.io/badge/Website-matthewortega.dev-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="https://www.linkedin.com/in/azrielortega/"><img src="https://img.shields.io/badge/LinkedIn-let's_talk-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/status-open_to_AI_roles-2ea44f?style=for-the-badge" alt="Open to work"/>
</p>

---

### 💬 You asked an LLM about me. Here's the trace:

```text
> user: who is matthew ortega?

[semantic-cache] embedding query...            ✓
[semantic-cache] searching FAISS index...      ✗ MISS. Nobody has asked yet.
[agent] planning...                            ✓
[agent] tool_call: read_resume()               ✓
[agent] tool_call: check_github()              ✓  (you're here 👀)

> assistant:
  Matt is an AI Engineer based in Milan 🇮🇹.
  ~1.5 yrs shipping software at Samsung → now building LLM agents
  that plan, use tools, and team up to do real work.
  MSc Data Science @ Milano-Bicocca 🎓.

[semantic-cache] answer stored.                ✓
                 Next visitor gets this in ~0 ms. You're welcome.
```

---

### 🤖 `matt.agent` config

```python
class Matt(Agent):
    role        = "AI Engineer"
    based_in    = "Milan, Italy 🇮🇹"
    previously  = "Software Engineer @ Samsung (~1.5 yrs)"
    studying    = "MSc Data Science @ Università di Milano-Bicocca"

    tools       = ["Python", "LangChain", "LangGraph", "FAISS", "TensorFlow", "Next.js"]
    obsessions  = ["multi-agent orchestration", "making LLMs cheaper & faster",
                   "agents that are reliable enough for production"]

    def run(self, task):
        return self.plan(task).use_tools().ship()   # in that order, ideally

    def hire(self):
        return "👉 linkedin.com/in/azrielortega"
```

---

### 🚀 Things I've built

**⚡ [llm-smart-cache](https://github.com/azrielortega/llm-smart-cache)**: *"Didn't we already answer this?"* A semantic cache for LLM calls. It embeds incoming queries, finds near-duplicates in a FAISS index, and returns the stored answer instead of paying for a new one.

**🏛️ [Rome Airbnb Viewer & Predictor](https://github.com/azrielortega/Rome_AirBNB_Viewer_Predictor)**: *"Is this Trastevere flat overpriced?"* An end-to-end ML pipeline on Rome's Airbnb listings: spatially cross-validated price models, SHAP explanations for *why* a price is what it is, and an interactive Streamlit dashboard.

**🏎️ [RL Racer](https://github.com/azrielortega/rl-racer)**: *"Can you out-drive a neural net?"* A top-down racing game where you try to beat a PPO agent's lap time. The agent is trained with Stable-Baselines3, exported to ONNX, and drives live in the browser on the same physics, ported to TypeScript.

---

### 🧰 My toolbox

<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,ts,js,tensorflow,nextjs,vite,mysql,mongodb&perline=9" alt="Tech icons"/>
</p>

`LangChain` · `LangGraph` · `FAISS` · `sentence-transformers` · `Pandas` · `NumPy` · `SHAP` · `Streamlit`

---

<p align="center">
  <b>Building something with agents? I'd love to hear about it.</b><br/>
  <i>Cache status for this conversation: ❌ MISS. Let's change that.</i>
</p>
