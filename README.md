# AI Mentor

A learning planner driven by an LLM. A short interview works out your goal, level, timeline and weekly hours. AI Mentor then builds a roadmap of milestones and topics, with lessons and a checkpoint quiz for each milestone, and changes the route when a quiz shows a weak topic.

![The trail map for the goal "Upskill DSA for job interviews": five milestones, each with a progress ring and its topics, such as Sliding Window and Two-Pointer Optimization (20 hours, available) and Binary Tree Traversal (12 hours, locked until its prerequisites are done)](docs/dashboard-roadmap.png)

## What it does

- **Sign up with email verification:** a 6-digit code, stored as a SHA-256 hash, that expires after 10 minutes, allows 5 wrong tries and can be resent after 60 seconds.
- **Interview:** a conversation with the LLM, up to 10 turns, that ends in a structured learner profile: goal, domain, level, timeline in weeks, hours per week, known skills, weak areas, learning style, motivation and constraints.
- **Roadmap:** generated in two passes, first the milestones and then the topics of each milestone. Each topic has an hour estimate and prerequisites, and stays locked until they are done.
- **Lessons and checkpoint quizzes:** each topic gets a generated lesson, and each milestone a generated quiz. A score of 70% passes. A topic counts as weak when its quiz score and its mastery score together, weighted 65 / 35, pass a threshold. The engine then inserts a remediation topic before it and raises its hour estimate by a quarter.
- **Study log and mastery:** logged sessions update a mastery score for each topic.
- **Coach chat:** an ongoing chat with the mentor, saved in Postgres, including help when you are stuck on a topic.
- **Nudges and weekly reviews:** a job checks everyone daily at 08:00. It sends a nudge by email and browser push after 3 or more days without a session, or when recent sessions look like a struggle. Another job writes a weekly review on Sunday at 18:00.
- **Any OpenAI-compatible model:** Gemini is set in `.env.example`, and Groq or a local Ollama work by changing three values. `MOCK_LLM=true` runs everything with scripted answers and no API key.

<table>
  <tr>
    <td width="50%"><img src="docs/landing1.png" alt="The landing page: the headline 'A route built around where you actually are.' with buttons to start the interview or log in"/></td>
    <td width="50%"><img src="docs/interview.png" alt="The interview: the mentor asks what you want to achieve and by when, the learner answers, and the mentor asks a follow-up about their language and data-structure experience"/></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/dashboard-coaching.png" alt="Coaching and reviews: a coach check-in button, weekly progress reviews, coaching nudge history and topic mastery, all empty for a new learner"/></td>
  </tr>
</table>

## Tech stack

| Part | Built with |
|---|---|
| Frontend | React 18, TypeScript, Vite 6, Tailwind CSS 4, React Router 6, Motion, Paper Design shaders |
| Backend | Node.js 20, Express 4, TypeScript, Prisma 5, Zod, JWT, bcrypt, node-cron, Nodemailer, web-push, pino |
| AI engine | Python 3.12, FastAPI, Pydantic 2, the OpenAI Python SDK pointed at any compatible provider |
| Storage | PostgreSQL 16 |
| Local infra | Docker Compose |

## Architecture

```mermaid
flowchart LR
  F[React frontend] -- REST + JWT --> B[Express backend]
  B -- Prisma --> PG[(PostgreSQL)]
  B -- HTTP --> E[FastAPI AI engine]
  E -- OpenAI-compatible API --> L[LLM: Gemini, Groq or Ollama]
  C[node-cron jobs] --> B
  B -- SMTP and web push --> U[Learner]
```

- **`frontend/`** has the landing page, signup with the code check, the interview chat, the trail map, lessons, quizzes, the study log and the coach chat.
- **`backend/`** owns accounts, all stored data and the scheduled jobs, and is the only service the frontend calls.
- **`mentor_ai_engine/`** does the LLM work: the interview, roadmap generation, lessons, quizzes, adaptation, chat, nudges and reviews. Its rules (pass mark, weakness threshold, inactivity days) are plain Python, so they can be tested without a model.

## Run it locally

You need Docker with Compose, and Node.js 20 for the backend's migrations and the frontend. These steps were run on 5 December 2026 with Docker Engine 29 and Node 20.20.

```bash
git clone https://github.com/yug0973/ai-mentor.git
cd ai-mentor
cp backend/.env.example backend/.env
cp mentor_ai_engine/.env.example mentor_ai_engine/.env
```

In `mentor_ai_engine/.env`, set `LLM_API_KEY` to a Gemini key from https://aistudio.google.com/, or add the line `MOCK_LLM=true` to run without one.

```bash
# 1. PostgreSQL, the AI engine and the backend
cd backend
docker compose up -d --build

# 2. Create the tables. Install first: without it, npx fetches the latest
#    Prisma, which no longer accepts this schema.
npm ci
npx prisma migrate deploy

curl http://localhost:4000/health    # {"status":"ok",...}
curl http://localhost:8000/health    # {"status":"ok","phases":{...}}

# 3. The frontend
cd ../frontend
npm install
npm run dev                          # http://localhost:5173
```

Sign up at http://localhost:5173/signup. Without real SMTP settings no email goes out, and the backend logs the verification code instead:

```bash
cd backend
docker compose logs backend | grep '"code"'
```

The engine's tests replace the LLM with canned replies, so they need no key:

```bash
cd mentor_ai_engine
pip install -r requirements.txt
python tests/test_roadmap_offline.py    # and the other tests/test_*_offline.py files
```

## A hard problem: getting structured data out of a chatty model

The interview and the roadmap are only useful if the model's reply becomes data the app can store: a profile with typed fields, and topics whose prerequisites point at real topics. Models don't reliably return clean JSON. They add a preamble, wrap it in code fences, stop halfway through, or skip the format and write the whole plan as prose.

- **Tagged blocks:** the model must put its JSON between tags such as `<PROFILE_COMPLETE>` or `<TOPICS>`. The engine extracts only that block, strips code fences, and validates it with Pydantic.
- **One corrective retry:** when a block fails to parse, the engine tells the model what went wrong and asks again. If the reply is still unusable, it falls back to safe output instead of failing the request.
- **Truncation and off-script replies:** an opening tag with no closing tag is treated as a cut-off reply, and the token limit was raised after this happened with Gemini. A reply over 500 characters, or with several Markdown headings, is treated as the model writing the plan in the chat. The learner sees "could you say a bit more about that?" rather than the raw output.
- **A hard stop:** after 10 turns the model must finish the profile with its best estimates.
- **The model never assigns ids:** it names prerequisites by topic title. The engine assigns `m1`, `t1`, ... itself and maps titles to ids, dropping any that point forward or to a topic that doesn't exist. So every prerequisite resolves to a real topic, and the lock order is a valid graph.

## Known limitations

Found by running and reading the code; not fixed yet.

- **An engine restart can replace a roadmap:** the engine keeps its copy of each roadmap in memory. After a restart, submitting a checkpoint quiz falls back to a placeholder roadmap, and the backend saves that placeholder over the learner's real roadmap in Postgres. The backend should send the stored roadmap with the request, or refuse to save a fallback.
- **Interviews live in memory:** an interview in progress is lost if the engine restarts, and the engine can only run as one process.
- **Verification codes in logs:** when an email fails to send, the code is written to the log. That is handy locally, but it should not happen in production.
- **Migrations are a manual step:** the backend container doesn't run them, and its production image leaves out the Prisma CLI.
