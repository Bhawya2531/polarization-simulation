# PolLab — Polarization Research Platform
### Replication of Donkers & Ziegler, ICWSM 2025

---

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set up environment
```bash
cp .env.example .env
# Edit .env — add your GROQ_API_KEY (free at console.groq.com)
```

### 3. Pre-run simulation (generates all bot content)
```bash
python run_simulation.py --quick    # 1 condition, fast test
python run_simulation.py            # all 6 conditions
```

### 4. Start the web app
```bash
python app.py
# Visit: http://localhost:5000
```

### 5. View research data
```
http://localhost:5000/researcher/data?key=igdtuw2024
http://localhost:5000/researcher/export?key=igdtuw2024
```

---

## LLM Providers (all free options)

| Provider | Cost | Speed | Setup |
|----------|------|-------|-------|
| **Groq** | Free | Very fast | `GROQ_API_KEY` from console.groq.com |
| **Ollama** | Free | Medium | Install from ollama.com, run locally |
| **Gemini** | Free tier | Fast | `GEMINI_API_KEY` from aistudio.google.com |
| OpenAI | Paid | Fast | `OPENAI_API_KEY` |

Switch provider in `.env`: `LLM_PROVIDER=groq`

---

## Project Structure

```
polarization_sim/
├── config.py              ← All settings (agents, LLM, network params)
├── app.py                 ← Flask app entry point
├── models.py              ← Database models (SQLAlchemy)
├── routes.py              ← All URL endpoints, frontend reads from DB here
├── run_simulation.py      ← Pre-run simulation, save to DB
│
├── agents/
│   ├── agent.py           ← Agent class + equations 7-13
│   ├── llm_service.py     ← Multi-provider LLM calls
│   └── population.py      ← Initialize agents, equations 4-5
│
├── network/
│   ├── social_network.py  ← Graph model, equations 14-18
│   └── recommender.py     ← Recommendation system, equations 19-22
│
├── simulation/
│   └── engine.py          ← Algorithm 1 from paper
│
└── templates/
    ├── index.html          ← Landing page
    ├── pre_survey.html     ← Pre-interaction survey
    ├── platform.html       ← Twitter-like interface (reads from DB via /api/feed)
    ├── post_survey.html    ← Post-interaction survey (5-point + 7-point scales)
    ├── my_profile.html     ← Participant profile page
    ├── debrief.html        ← Debrief after study
    └── researcher_data.html← Data dashboard for researchers
```

---

## Equations Implemented

| Equation | Description | File |
|----------|-------------|------|
| Eq 4 | Normal opinion distribution (moderate) | population.py |
| Eq 5 | Bimodal opinion distribution (polarized) | population.py |
| Eq 6 | Posting probability by influencer status | agent.py |
| Eq 7 | Reaction probability P_react | agent.py |
| Eq 8 | Opinion assessment function π (cached) | llm_service.py |
| Eq 9-11 | Opinion alignment ρ_sim, ρ_opp, ρ | agent.py |
| Eq 12 | Sigmoid function φ | agent.py |
| Eq 13 | Opinion strength ψ | agent.py |
| Eq 14-16 | Social network graph G=(V,E) | social_network.py |
| Eq 17 | Probabilistic initial connections | social_network.py |
| Eq 18 | Influence score η | social_network.py |
| Eq 19 | Eligible messages M_Ai | recommender.py |
| Eq 20 | Agent recommendation R_Ai | recommender.py |
| Eq 21 | Default popularity scoring Sp | recommender.py |
| Eq 22 | Collaborative scoring Sc | recommender.py |

---

## How frontend reads from database

1. `run_simulation.py` saves all bot posts to `BotPost` table
2. `routes.py /api/feed` queries `BotPost`, applies recommendation scoring, returns JSON
3. `platform.html` JavaScript fetches `/api/feed` and renders posts
4. Participant interactions are saved to `UserInteraction` table
5. `/researcher/data` reads all tables and displays dashboard
