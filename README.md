# Hi, I'm Sriram Ettikala 👋

Computer Science undergraduate building backend systems in Java and Spring Boot. I like problems where performance, reliability, and correctness matter, and I learn by building things from scratch and measuring them.

## 🔥 Featured Projects

### [TradeFlow](https://github.com/caals666/TradeFlow) *(in progress)*
A microservices-based trading platform built with Spring Boot and orchestrated with Docker Compose.
- Separate services for **users**, **orders**, **portfolio**, **market data**, **notifications**, and an **AI service**, all behind an **API gateway**
- User service with Bcrypt password hashing and a layered controller / service / repository structure
- **Stack:** Java, Spring Boot, Docker Compose

### [redis](https://github.com/caals666/redis)
A Redis-compatible in-memory server built from scratch in Java 21: RESP protocol, virtual threads, and key expiry.
- Supports `GET`, `SET` (with expiry), `DEL`, `EXISTS`, `ECHO`, `PING`, and `INFO`; works with the standard `redis-cli` and `redis-benchmark`
- Profiled and optimised step by step: **~42k → ~80k req/s** (removed logging, `TCP_NODELAY`, 64 KB buffers), then **~80k → ~500k req/s pipelined** (one read syscall per batch)
- **Stack:** Java 21, Maven, virtual threads, `ConcurrentHashMap`

## 🧪 Other Projects

- **[weather-spring](https://github.com/caals666/weather-spring)**: Weather API wrapper using Spring Boot with Redis cache-aside (Spring Cache) over Visual Crossing, plus a React UI and Docker Compose
- **[ai-podcast-rag](https://github.com/caals666/ai-podcast-rag)**: Turns a YouTube link into clickable chapter timestamps using yt-dlp, Whisper, Groq, and sentence-transformers
- **[rag-cyber-defense](https://github.com/caals666/rag-cyber-defense)**: Retrieval-Augmented Generation for cyber defense, built with a team of 5 for NGIT Project School

## 🛠️ Technologies

- **Languages:** Java, Python, JavaScript
- **Backend:** Spring Boot, Redis, REST APIs, Docker, Flask, FastAPI
- **Web:** React, Next.js

## 🎓 Education

- B.E. Computer Science, Neil Gogte Institute of Technology (Expected 2029)
- Harvard CS50x (2025)

## 📫 Contact

- Email: ettikalasriram@outlook.com
- LinkedIn: [Sriram Ettikala](https://www.linkedin.com/in/sriram-ettikala666)
- LeetCode: [strink](https://leetcode.com/u/strink/)
- Codeforces: [str1nk](https://codeforces.com/profile/str1nk)
