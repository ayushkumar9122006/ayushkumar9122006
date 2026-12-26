# Hi, I'm Ayush Kumar

**Software Developer | AI/ML Enthusiast | Full-Stack Engineer**

I'm a B.Tech Mechanical Engineering student at IIT Patna. I build full-stack applications, backend services and AI tools, and I like problems where correctness matters: scoring an exam fairly, never double-booking a resource, or answering only from the evidence.

[LinkedIn](https://www.linkedin.com/in/ayush-kumar-bb342327b) · [QuiZee, live](https://quizee-family.vercel.app)

## Featured projects

### QuiZee: JEE mock tests on a real exam screen

A full-stack test platform. An admin turns a question-paper PDF into a test. Students write it on a CBT-style screen, then see their rank, chapter analysis and what to fix next.

- Scoring runs on the server, and answer keys never reach the browser before submission.
- Reading saved statistics cut the progress page from 18 s to 0.5 s (benchmark: 2,000 students × 10 tests).
- Lab load test: 250 students writing at once, p95 81 ms, no errors.

React · FastAPI · PostgreSQL · SQLAlchemy · PyMuPDF. Built with [Akshat Agrawal](https://github.com/Akshat2401MM02). The code is private; the [app is live](https://quizee-family.vercel.app).

### More work

| Project | What it does | Built with |
|---|---|---|
| [DBChangeLab](https://github.com/ayushkumar9122006/DBChangeLab) | Shows what a database change may break: links application code to schemas, analyses migrations and rehearses changes on disposable copies | Python, TypeScript, React, PostgreSQL, Docker |
| [Context Compression for AI Agents](https://github.com/ayushkumar9122006/Context-Compression-for-AI-Agents) | Keeps an agent's memory in a knowledge graph, so the prompt carries current facts instead of the whole transcript | Python |
| [Deepfake Detection](https://github.com/ayushkumar9122006/DEEPFAKE-DETECTION) | Research prototype that studies detection without labelled training data. It does not yet beat chance on the test sets | PyTorch, scikit-learn, OpenCV |
| [Blanket Run](https://github.com/ayushkumar9122006/blanket-run-winterhack) | Hackathon team project: coordinates blanket deliveries, and two volunteers can never claim the same load | AWS Lambda, DynamoDB, React |
| [CampusGrid](https://github.com/ayushkumar9122006/campus-grid-backend) | Reservation API that prevents double bookings with row locks, with role-based access and an audit log | FastAPI, PostgreSQL, SQLAlchemy |
| [WiseWallet](https://github.com/ayushkumar9122006/wise-wallet) | Personal finance app for transactions and spending analytics (collaborative project) | Django, React, TypeScript |

**In progress:** OmniMind AI, a retrieval system that answers questions across PDFs, slides, images and lecture videos, and links each claim to its source.

## Technical skills

| Area | Tools |
|---|---|
| Languages | Python, JavaScript, TypeScript, SQL, C++, C |
| Backend | FastAPI, Django, Flask, Node.js, Celery, Redis, Kafka |
| Frontend | React, Vite, HTML, CSS |
| AI and data | PyTorch, scikit-learn, Pandas, NumPy, FAISS, Sentence Transformers, retrieval-augmented generation |
| Databases and tools | PostgreSQL, Supabase, Docker, Git, GitHub Actions, Linux |

## Education

**Indian Institute of Technology Patna**, B.Tech in Mechanical Engineering, 2024–2028. Current CPI: 8.19.

My two fields meet in the [2D heat conduction solver](https://github.com/ayushkumar9122006/HMT_heat_plate_project), a team course project that checks a finite-difference solution against a Fourier-series one.

## Current interests

- Retrieval systems that cite their sources and admit when the answer is missing
- Memory and context management for AI agents
- Backends that stay correct when many people act at once
