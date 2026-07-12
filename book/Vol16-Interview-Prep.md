# 📘 Volume 16 — Interview Preparation

> The viva/interview is the final gate. It tests **fundamentals + confidence + communication**, not obscure trivia. This volume consolidates HR, technical, and scenario questions with model answers.

## Table of Contents
1. [Interview Strategy](#1-interview-strategy)
2. [HR & Behavioral Questions](#2-hr--behavioral-questions)
3. [Technical Questions by Topic](#3-technical-questions-by-topic)
4. [System Design Basics](#4-system-design-basics)
5. [Coding Interview Patterns](#5-coding-interview-patterns)
6. [Scenario & Leadership Questions](#6-scenario--leadership-questions)
7. [Government Viva Specifics](#7-government-viva-specifics)
8. [Final Do's and Don'ts](#-final-dos-and-donts)

---

## 1. Interview Strategy

- **Dress formally**, arrive early, greet politely, carry documents (CV, certificates, admit card).
- Be **confident but humble**; maintain eye contact; speak clearly and slowly.
- **Structure answers:** definition → explanation → example. For behavioral, use **STAR** (Situation, Task, Action, Result).
- If you don't know: *"I'm not certain, but my approach would be…"* — never bluff.
- Know your **CV and final-year project** deeply — expect deep questions on them.
- Prepare 2–3 **questions to ask** the panel (shows interest).

---

## 2. HR & Behavioral Questions

**With model answers/approach:**
1. **Tell me about yourself.** → Brief: education → skills → relevant experience → why this role. (2 min, professional.)
2. **Why do you want this job?** → Align your skills with the role + desire to serve/contribute (govt: public service).
3. **Why should we hire you?** → Match your strengths to job requirements + reliability.
4. **Strengths & weaknesses.** → Real strength with example; a genuine weakness + how you're improving it.
5. **Where do you see yourself in 5 years?** → Growth within the organization, more responsibility, skill development.
6. **Why leave your current job?** → Positive framing (growth, learning) — never bad-mouth.
7. **Handle pressure / tight deadline?** → Prioritize, stay calm, example.
8. **Biggest achievement / failure?** → STAR; from failure show learning.
9. **Salary expectation?** → For govt: as per the pay scale; otherwise, a researched range.
10. **Do you have any questions?** → Ask about team, growth, expectations.

**Other common HR:** teamwork, conflict resolution, leadership example, relocation willingness, why gap in study/work, how you handle criticism.

---

## 3. Technical Questions by Topic

*(These consolidate the viva sets from Volumes 1–14. Answer in one or two crisp lines.)*

**Programming (C):**
- What is a pointer? Difference between `malloc` and `calloc`? What is a memory leak? Call by value vs reference? What does `static` do? Recursion base case?

**OOP:**
- Four pillars? Overloading vs overriding? Virtual function? Abstract class vs interface? What is polymorphism? Encapsulation vs abstraction?

**Data Structures:**
- Stack vs queue? Array vs linked list? Time complexity of BST operations? What is a hash table's average complexity? Difference between tree and graph?

**Algorithms:**
- Quick sort worst case? Which sorts are stable? BFS vs DFS? When does Dijkstra fail? DP vs greedy? Complexity of binary search?

**Database:**
- Normalization forms? ACID properties? Primary vs foreign key? DELETE vs TRUNCATE? Types of joins? Index trade-off? SQL vs NoSQL?

**Operating Systems:**
- Process vs thread? Deadlock conditions? Semaphore vs mutex? Paging vs segmentation? What is virtual memory? Scheduling algorithms?

**Networking:**
- OSI layers? TCP vs UDP? What happens when you type a URL? Subnetting? DNS/DHCP/ARP? HTTP status codes?

**Security:**
- CIA triad? Symmetric vs asymmetric encryption? Hashing vs encryption? SQL injection & prevention? What is HTTPS?

**Software Engineering / Web:**
- SDLC models? Agile/Scrum? Git commands? REST API? What is CI/CD? Microservices vs monolith?

---

## 4. System Design Basics

For higher posts, expect light system-design questions:
- **Scalability:** vertical (bigger server) vs horizontal (more servers).
- **Load balancer** — distributes traffic.
- **Caching** (Redis) — reduce DB load.
- **Database:** SQL vs NoSQL choice; replication; sharding; indexing.
- **CDN** for static content.
- **Message queues** for async processing.
- **CAP theorem** trade-offs.

**Approach to a design question:** clarify requirements → estimate scale → high-level components → database schema → identify bottlenecks → discuss trade-offs.

Example: *"Design a URL shortener"* → hash/encode long URL → store mapping in DB → redirect on lookup → cache popular URLs → handle collisions.

---

## 5. Coding Interview Patterns

Common problem patterns (from Vol 4 & 5):
- **Arrays/strings:** two pointer, sliding window, prefix sum.
- **Hashing:** frequency count, two-sum.
- **Sorting/searching:** binary search variants.
- **Linked list:** reverse, cycle detection, merge.
- **Stack/queue:** valid parentheses, next greater element.
- **Trees:** traversals, height, BST validation, LCA.
- **Graphs:** BFS/DFS, shortest path, cycle detection, topological sort.
- **DP:** Fibonacci, knapsack, LCS, coin change.
- **Recursion/backtracking:** permutations, N-Queens.

**Approach:** understand → examples/edge cases → brute force → optimize → code → test → state complexity.

---

## 6. Scenario & Leadership Questions

1. **A teammate disagrees with your design — what do you do?** → Listen, discuss trade-offs objectively, seek data/consensus.
2. **Production is down at 2 AM — steps?** → Assess impact, check logs/monitoring, isolate, rollback if needed, communicate, post-mortem.
3. **You're behind schedule — how do you handle it?** → Reprioritize, communicate early, cut non-essentials, ask for help.
4. **How would you improve an existing slow system?** → Profile → find bottleneck → cache/index/optimize queries → scale.
5. **Lead a small team — how do you assign work?** → By strengths, clear goals, track progress, support blockers.
6. **How do you keep skills updated?** → Courses, documentation, side projects, communities.

---

## 7. Government Viva Specifics

- Expect questions on **basics of your subject**, your **university project**, general knowledge, **Bangladesh affairs**, and current ICT initiatives (Digital/Smart Bangladesh).
- Be ready to explain **why you want a government job** (stability, service, contribution to Digital Bangladesh).
- Some panels ask **general knowledge / current affairs** and simple **aptitude/math**.
- Be respectful, patient, and honest. Panels value **calmness and clarity** over showing off.
- Common: "Explain your project", "What is your favorite subject and why?", "What is [core concept]?", "How will you contribute to this department?"

---

## ✅ Final Do's and Don'ts

**DO:**
- Master the fundamentals cold (this book's cheat sheets).
- Practice speaking answers aloud / mock interviews.
- Structure: definition → explanation → example.
- Stay calm, admit when unsure, reason aloud.
- Research the organization and role.

**DON'T:**
- Bluff or memorize without understanding.
- Bad-mouth previous employers.
- Give one-word answers or ramble.
- Argue with the panel.
- Neglect your own CV/project details.

---

# 📄 Quick Revision — "Fundamentals I Must Answer Instantly"
```
C: pointer, malloc/calloc, call by value/ref, static, recursion base case
OOP: 4 pillars, overload vs override, virtual fn, abstract vs interface
DS: stack/queue, array/linkedlist, BST O(logn), hash O(1), heap
ALGO: sort complexities, quicksort worst O(n²), BFS/DFS, Dijkstra(no neg), DP vs greedy
DB: normalization, ACID, keys, joins, DELETE vs TRUNCATE, SQL vs NoSQL
OS: process vs thread, deadlock 4 conditions, mutex vs semaphore, paging, virtual memory
NET: OSI 7, TCP vs UDP, DNS/DHCP/ARP, subnetting, HTTP codes
SEC: CIA, symmetric vs asymmetric, hashing, SQLi/XSS/CSRF
SE/WEB: SDLC, Agile, Git, REST, CI/CD, microservices
BD: independence 16 Dec, constitution, Digital→Smart Bangladesh, ICT bodies
HR: tell about yourself, why this job, strengths/weaknesses, STAR method
```

# 🔁 Revision Notes
- Interview = fundamentals + confidence + communication.
- Use STAR for behavioral; definition-explanation-example for technical.
- Never bluff; reason aloud when unsure.
- Know your CV & project deeply.
- Revise every volume's cheat sheet — those are your instant-answer bank.
- Prepare HR answers and 2–3 questions for the panel.
- For govt viva: subject basics + project + Bangladesh/ICT affairs + calm demeanor.

---
*End of Volume 16 — and the 16 core volumes. Next: Appendix A (Previous Questions) and Appendix B (Mock Exams).*
