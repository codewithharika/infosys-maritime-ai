# Agentic AI for Maritime Freight Pricing and Route Optimization
🚢 FreightQuote AI

An AI-powered freight quoting and shipment-operations platform. A customer asks for a quote (origin port, destination port, cargo, weight, HS code) and a pipeline of cooperating agents plans a real sea route, checks weather and customs, prices the cargo with machine learning, protects the margin and produces shipping documents. Operations teams watch a live map of vessels, ports and storms, approve risky quotes, run what-if scenarios and ask an AI Copilot questions in 35 languages.

Built with FastAPI · SQLite · LangGraph · scikit-learn · Qwen2.5 · NLLB-200 · ECharts · Leaflet.

🎥 Demo

✨ Features
Area	What it does
Instant quotes	Customer enters origin, destination, cargo, weight and HS code. The system returns route, transit days, price, margin and required documents.
Real sea routing	Dijkstra routing over a 1° ocean grid built from the world coastline, with real canals and straits (Suez, Panama, Malacca, Hormuz, Gibraltar, Bosphorus…). No leg crosses land.
Route alternatives	Compares Default / Avoid Suez / Avoid Panama / Avoid Malacca / Avoid Hormuz / Avoid storms by distance, days, freight cost and weather penalty, and tags Recommended / Fastest / Shortest.
ML pricing	RandomForestRegressor predicts base cost from distance, cargo weight, cargo type and congestion level (R² and RMSE shown in the app).
Congestion prediction	RandomForestClassifier predicts port congestion level (Low / Medium / High) from congestion index, dwell days, month, weekday and cargo.
Weather risk	Live wind and wave data per port from Open-Meteo (free, no key), with a simulated fallback when offline. Storms can be injected to test re-routing.
Customs agent	Looks up the HS chapter, duty %, restricted goods and required documents, and flags missing documents. Documents can be attached later.
Margin agent	Sets target margin by customer tier (Platinum / Gold / Silver / Bronze) and credit risk, then computes final price and margin %.
Document agent	Generates Bill of Lading and Packing List PDFs for each quote.
Approvals	Quotes above $50,000 need admin approval; margins below 10% raise a review ticket; high weather risk raises a re-route ticket. Multi-step approval chains are supported.
Anomaly detection	IsolationForest over price-to-cost ratio, margin and fuel share flags mispriced or tampered quotes.
Live Command Center	Live map of vessels, ports (colored by congestion) and storm cells, tickets, agent scores, anomalies, knowledge graph and entity explorer.
Digital Twin	Stack several shocks at once (storm, congestion, fuel, closed chokepoints, customs…), re-run the real agents on a private copy of the database, see money impact with Monte Carlo uncertainty, rank mitigations, save and compare scenarios. The live data is never touched.
AI Copilot	Ask questions in plain English or in any of 35 languages. Answers come from read-only SQL, so numbers are exact. Includes follow-ups, typo repair, charts, CSV export, "show SQL", voice input and saved chats.
Knowledge base (RAG)	Hybrid search (BM25 + multilingual embeddings fused with RRF, then a cross-encoder reranker) over policy documents you upload. Includes a recall@k evaluator.
Teach the Copilot	Admins add answers for questions the Copilot could not answer; unanswered questions are logged for review. Taught Q&A can be imported and exported as CSV.
Document translator	Translate documents between 35 languages with NLLB-200.
Reports	Print-ready PDF reports and CSV exports with KPIs, charts, tables, narrative and a prioritised action list.
Data Feed Center	Upload CSV/Excel, point at a URL or use a folder inbox, or POST to /ingest/{table}. Rows are validated and auto-mapped, bad rows are quarantined with a reason, then agents re-run.
Notifications	In-app alerts, e-mail, daily digest, Slack, Microsoft Teams and Twilio SMS (all optional).
Security and privacy	Role-based access, JWT cookie sessions, lockout, rate limits, security headers, data retention, PII masking, and data-subject export / erase.
🧠 How a quote is produced
Customer request
      │
      ▼
 Route agent ──► Weather agent ──(High risk?)──► re-plan avoiding chokepoints & retry
      │                                   
      ▼
 Pricing agent (ML) ──► Customs agent ──► Margin agent ──► Document agent ──► Alert agent
                                                                                   │
                                           quote > $50k → admin approval ◄─────────┤
                                           margin < 10% → margin review ◄──────────┤
                                           high weather → re-route ticket ◄────────┘

The pipeline is a LangGraph graph of seven agents. Five background "watch" agents (route, weather, customs, quote, anomaly) keep monitoring live shipments and raise tickets on their own.

👥 Roles and access
Role	Can do
Admin	Everything, including users, runtime/GPU panel, data feeds, approvals, policies, governance.
Operations Manager	Routes, carriers, weather, customs, Digital Twin, reports, approvals, data feeds.
Freight Broker	Quotes, carriers, margin, Digital Twin, reports.
Auditor	Read-only view of all agent pages, reports and approvals.
Customer	Request quotes, view own notifications, use the Copilot.
Demo logins
Role	E-mail	Password
Admin	admin@infosys.com	Admin@123
Operations Manager	ops@infosys.com	Demo@1234
Freight Broker	broker@infosys.com	Demo@1234
Auditor	auditor@infosys.com	Demo@1234
Customer	customer@infosys.com	Demo@1234

These accounts exist only when DEMO_MODE=1. For anything beyond a demo set DEMO_MODE=0 and a strong ADMIN_PASSWORD.

🖥️ App pages
AI Copilot – chat, knowledge base, document translator
Approvals – awaiting / history, multi-step approval chain
Agent 1 · Route AI – best route, alternatives, map
Agent 2 · Spot Quotes – request and preview quotes
Agent 3 · Carriers – carrier scoring (rating, on-time %, cost index, risk)
Agent 4 · Weather Risk – port and route weather, storm injection
Agent 5 · Margin – margin by customer tier
Agent 6 · Customs – duty, restrictions, document checklist
Digital Twin – multi-shock what-if with Monte Carlo
Reports – PDF and CSV
Notifications – alerts, e-mail, digest
Data Feed Center – upload, URL, folder inbox, rejected rows
Admin – runtime, users, roles, policies, governance
My Profile – avatar, language, alert preferences, password
Command Center – operations map, agents, anomalies, knowledge graph, explorer
🏗️ Architecture
┌──────────────────────────────┐        ┌────────────────────────────────┐
│ Browser (single-page app)    │        │ Background worker process      │
│ ECharts · Leaflet · TopoJSON │        │ simulator · agent cycles ·     │
│ server-driven UI blocks      │        │ escalation · feed threads ·    │
└──────────────┬───────────────┘        │ daily digest                   │
               │ HTTPS / SSE            └───────────────┬────────────────┘
┌──────────────▼───────────────┐                        │
│ FastAPI server (uvicorn :8000)│◄───────── SQLite (WAL) ┘
│ auth · RBAC · pages · Copilot │          users · shipments · quotes · ports ·
│ RAG · reports · hardening     │          carriers · vessels · tickets · audit log
└──────────────┬───────────────┘
               │
   ┌───────────▼─────────────────────────────────────────────┐
   │ Models: Qwen2.5 (chat) · NLLB-200 (translation) ·       │
   │ multilingual MiniLM (embeddings) · MS-MARCO reranker     │
   └──────────────────────────────────────────────────────────┘
Tech stack
Layer	Technology
Backend	FastAPI, Uvicorn, PyJWT, python-multipart
Agents	LangGraph
ML	scikit-learn (RandomForest, IsolationForest), Prophet (optional trend forecast), VADER sentiment
LLM	Qwen2.5-7B / 3B / 1.5B Instruct (picked automatically from available GPU memory), 4-bit via bitsandbytes
Translation	facebook/nllb-200-distilled-600M (35 languages)
Retrieval	BM25 + paraphrase-multilingual-MiniLM-L12-v2 + cross-encoder/ms-marco-MiniLM-L-6-v2
Data	SQLite, pandas, NumPy, SciPy
Reports	ReportLab, Matplotlib
Frontend	Vanilla JS, ECharts, Leaflet, TopoJSON (all bundled, no third-party CDN)
Weather	Open-Meteo forecast and marine APIs
Project structure
app/
├── server.py            # FastAPI routes (auth, pages, Copilot, quotes, feeds, reports)
├── worker.py            # background process: simulator, agent cycles, digest
├── domain_freight.py    # 7 quote agents, ML models, vessels, re-route loop, PDFs
├── live_engine.py       # shared agent runtime, tickets, approvals, audit log
├── seanav.py            # ocean mask + Dijkstra sea routing
├── alts.py              # route / port / outlet alternatives
├── copilot_pro.py       # SQL-only Copilot (small talk, typo repair, follow-ups, teach)
├── analyst.py, qa.py    # explanations and whitelisted NL→SQL engine
├── rag.py, kb_pack.py   # hybrid RAG and sample policy pack
├── gpu.py, lang_pack.py # model loading, translation, 35 languages
├── twin.py, twin2.py    # Digital Twin
├── mc.py, mc_sims.py    # Monte Carlo risk panels
├── sim_fq.py            # freight simulators
├── authx.py, live_rbac.py, hardening.py, privacy.py
├── data_feeder.py, validate.py, persist.py, mailer.py, weather.py
├── views_*.py, blocks.py  # server-driven page builders
├── db.py, seed_data.py, scale_data.py
└── static/              # index.html, app.js, style.css, vendor libraries
🚀 Getting started
Option A – Google Colab (GPU, full AI features)
Open FreightQuote_AI.ipynb in Google Colab.
Runtime → Change runtime type → T4 GPU (or better).
(Optional) add secrets in the 🔑 panel (see Configuration).
Runtime → Run all.
The last cell prints an HTTPS link. Open it and sign in.

The first start downloads NLLB-200 and Qwen2.5 in the background. You can sign in while they load.

Option B – Docker (CPU-only, runs on any laptop)

Requirements: Docker Desktop. No GPU needed.

powershell
# 1. Go to the project folder
cd C:\freightquote-docker\freightquote-docker

# 2. Create your environment file from the template
copy .env.example .env
#    then edit .env and fill in only what you need

# 3. Build and start
docker compose up -d

# 4. Open the app
start http://localhost:8000

Useful commands:

powershell
docker compose logs -f        # watch the logs
docker compose ps             # check health
docker compose down           # stop
docker compose up -d --build  # rebuild after code changes

The Docker build runs on CPU, so large models start slower and chat/translation can be slower than on a Colab T4. All quote, routing, pricing, map, approval, Digital Twin and report features work the same.

🔧 Configuration

Set these as Colab secrets or in your .env file. Everything is optional.

Variable	Purpose
EMAIL_ID, EMAIL_PASSWORD	Gmail address and app password for e-mail OTP, e-mailed reports and the daily digest
ALERT_EMAIL_TO	Where alert e-mails go
SLACK_WEBHOOK_URL, TEAMS_WEBHOOK_URL	Chat alerts
TWILIO_SID, TWILIO_TOKEN, TWILIO_FROM, ALERT_SMS_TO	SMS alerts
HF_TOKEN	Faster Hugging Face model downloads
LLM_MODEL	Force a specific chat model instead of auto-select
NLLB_MODEL	Override the translation model
JWT_SECRET_KEY	Session signing key (a random one is generated and stored if omitted)
ADMIN_EMAIL_ID, ADMIN_PASSWORD	Admin account
DEMO_MODE	1 shows demo accounts on the login page, 0 for production
PERSIST_DIR	Folder where the database is kept between restarts
INGEST_KEY	API key for POST /ingest/{table}
NGROK_AUTHTOKEN	Optional ngrok fallback link in Colab

⚠️ Never commit passwords or app passwords. Keep them in .env (already in .gitignore) and only commit .env.example. If a secret was ever pushed to GitHub, revoke it and create a new one.

Without EMAIL_ID / EMAIL_PASSWORD the app runs in demo mode: password-reset codes are shown on screen instead of being e-mailed.

🔌 API highlights
Method	Endpoint	Purpose
POST	/api/login, /api/register, /api/otp, /api/reset	Authentication and password reset
GET	/api/health	Health check (used by Docker)
POST	/api/freight/quote	Run the quote pipeline
POST	/api/freight/storm, /api/freight/reroute	Inject a storm, re-plan a route
POST	/api/freight/attach, /api/freight/readdoc	Attach or read customs documents
POST	/api/copilot	Ask the Copilot
POST	/api/copilot/teach	Teach the Copilot an answer
POST	/api/kb/upload, /api/kb/search	Knowledge base
POST	/api/translate_doc	Translate a document
POST	/api/twin/run, /api/twin/compare	Digital Twin
POST	/ingest/{table}	Push data (header X-API-Key)
GET	/api/report/{id}, /api/export/{table}.csv	Reports and exports
GET	/api/stream	Live updates (server-sent events)
🧪 Testing

A smoke test logs in, opens every page the role can see, asks the Copilot exact-data questions and checks the answers against the database:

bash
python selftest.py http://localhost:8000 admin@infosys.com 'Admin@123'
🔒 Security notes
Passwords hashed with PBKDF2-SHA256 (120,000 iterations)
Progressive lockout after failed logins (5 min, 15 min, then permanent)
HttpOnly JWT cookie sessions with server-side revocation
Per-IP rate limits on auth routes, request IDs, JSON access log
Security headers including CSP, frame protection and permissions policy
Errors never leak tracebacks
Copilot SQL is read-only, with table and column names from a fixed whitelist and values always bound as parameters
Retention policy, PII inventory and masking, and data-subject export / erase
⚠️ Notes and limitations
Port coordinates and rate data are synthetic / approximate for demonstration. Replace them with UN/LOCODE or World Port Index data and your own rate history through the Data Feed Center.
Sample policy documents in the knowledge base are illustrative. Upload your own.
Transit time uses a fixed 14-knot vessel speed and simple cost assumptions (shown on each page).
This is a demo project, not financial or legal advice for real shipments.
📄 License

This project is licensed under the [MIT License](LICENSE).

🙌 Author

Built as part of the **Infosys Springboard 7.0 Internship** by Team:

S.No	Collaborator Name	Role / Responsibility
1	Gollapelli Harika	Docker implementation, system integration, and bringing Milestone 4 to its final stage.
2	Chetana Kulkarni	Docker implementation and identifying 200+ questions that the Copilot could not initially answer, followed by incorporating them into its knowledge base.
3	Yesaswi Sushma Peela	User Interface (UI) design and development.
4	Sneha Tripathi	Model fine-tuning and performance improvement.
5	Alisetti Ranga Triveni	Project presentation (PPT) preparation
