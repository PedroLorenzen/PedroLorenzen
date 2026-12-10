<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:6366F1&height=220&section=header&text=Christian%20Lorenzen&fontSize=45&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Technical%20Lead%20%7C%20AI%20%26%20Automation&descAlignY=60&descSize=18" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=1000&color=818CF8&center=true&vCenter=true&width=850&lines=Building+Intelligent+Systems;From+Proof+of+Concept+to+Production;Bridging+Business+and+Technology;AI+%7C+Automation+%7C+Architecture)](https://git.io/typing-svg)

<br>

![Role](https://img.shields.io/badge/Technical_Lead-312E81?style=flat-square)
![Focus](https://img.shields.io/badge/Applied_AI-6366F1?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-0891B2?style=flat-square)
![Location](https://img.shields.io/badge/Denmark-DK-DC2626?style=flat-square)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/christian-pedro-fernandez-lorenzen-296151238/)
[![Proton Mail](https://img.shields.io/badge/Proton_Mail-Contact-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white)](mailto:christianplorenzen@proton.me)

</div>

---

## 👋 A Little About Me

I'm a **Technical Lead** working at the intersection of software
engineering, artificial intelligence and business operations.

I combine hands-on development with technical leadership and
direct client collaboration — turning business challenges into
intelligent, maintainable software solutions.

My interests revolve around applied AI, system architecture,
API integrations and automating the things that shouldn't
require manual work.

> Understand the problem. Validate the idea. Build the solution.

---

## ⚡ Beyond the Code

<div align="center">

![Client Advisory](https://img.shields.io/badge/Client_Advisory-2563EB?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-7C3AED?style=for-the-badge)
![Prototyping](https://img.shields.io/badge/Prototyping-EA580C?style=for-the-badge)
![Delivery](https://img.shields.io/badge/Delivery-059669?style=for-the-badge)

</div>

<details>
<summary>🤝 <b>Business meets technology</b></summary>
<br>

Working directly with clients, discovering requirements,
identifying opportunities and translating business challenges
into technical solutions.

Combining technical consultancy with an understanding of
the client's operations and business objectives.

</details>

<details>
<summary>🧪 <b>From idea to proof of concept</b></summary>
<br>

Exploring emerging technologies, designing solutions,
building prototypes and validating technical feasibility.

Presenting proofs of concept, demonstrating functionality
and discussing implementation strategies directly with clients.

</details>

<details>
<summary>🚀 <b>From prototype to production</b></summary>
<br>

Hands-on software engineering, API integrations,
automated workflows and application development.

Taking responsibility for testing, versioning, release
preparation, deployment and presenting new versions to clients.

</details>

<details>
<summary>🧭 <b>Leading beyond the code</b></summary>
<br>

Establishing internal technical standards, development
processes and engineering practices.

Onboarding colleagues, providing technical training,
sharing knowledge and improving the tools and workflows
that enable developers to deliver better solutions.

</details>

<details>
<summary>🔄 <b>Explore my solution lifecycle</b></summary>
<br>

```mermaid
flowchart LR
    A[Discover] --> B[Design]
    B --> C[Prototype]
    C --> D[Present]
    D --> E[Build]
    E --> F[Test]
    F --> G[Release]
    G -.-> A

    style A fill:#312E81,color:#fff,stroke:#6366F1
    style B fill:#312E81,color:#fff,stroke:#6366F1
    style C fill:#312E81,color:#fff,stroke:#6366F1
    style D fill:#312E81,color:#fff,stroke:#6366F1
    style E fill:#312E81,color:#fff,stroke:#6366F1
    style F fill:#312E81,color:#fff,stroke:#6366F1
    style G fill:#065F46,color:#fff,stroke:#10B981
```

</details>

---

## 🤖 Current Project

<div align="center">

# J.A.R.V.I.S.

### An Intelligent Business Assistant

![Status](https://img.shields.io/badge/Status-In_Development-F59E0B?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Modular-6366F1?style=for-the-badge)
![Type](https://img.shields.io/badge/Project-Applied_AI-0891B2?style=for-the-badge)

*Connecting artificial intelligence, business systems and
organizational knowledge through a conversational interface.*

</div>

JARVIS is my personal engineering project exploring how
LLMs can interact with real business systems, retrieve
relevant knowledge and execute controlled workflows.

The objective is to build something beyond a traditional
chatbot — an assistant capable of understanding business
context and interacting with existing applications.

### 🎯 What I'm Building

| | Capability |
| :---: | :--- |
| 💬 | Conversational interface through Zoho Cliq |
| 🧠 | Context-aware responses using LLMs and RAG |
| 🔍 | Semantic search across organizational knowledge |
| 🔗 | Integration with Zoho CRM and Zoho Desk |
| ✍️ | AI-generated customer support drafts |
| ⚙️ | Intelligent workflow orchestration |
| 🔐 | Controlled actions and secure data handling |

### 🏗️ Planned Architecture

```mermaid
flowchart TD
    USER[User] <--> CLIQ[Zoho Cliq]
    CLIQ <--> CORE[NestJS Core]
    CORE <--> ORCH[Orchestration Layer]

    ORCH <--> AI[Python AI Service]
    AI <--> LLM[Large Language Model]
    AI <--> RAG[RAG Pipeline]
    RAG <--> VECTOR[(Vector Database)]

    ORCH <--> VALID[Validation and Access Control]
    VALID <--> CRM[Zoho CRM]
    VALID <--> DESK[Zoho Desk]

    DESK --> DRAFT[AI Generated Draft]
    DRAFT --> APPROVAL[Human Review]

    style USER fill:#0F172A,color:#fff,stroke:#64748B
    style CLIQ fill:#312E81,color:#fff,stroke:#818CF8
    style CORE fill:#312E81,color:#fff,stroke:#818CF8
    style ORCH fill:#4338CA,color:#fff,stroke:#818CF8
    style AI fill:#164E63,color:#fff,stroke:#22D3EE
    style LLM fill:#164E63,color:#fff,stroke:#22D3EE
    style RAG fill:#164E63,color:#fff,stroke:#22D3EE
    style VECTOR fill:#164E63,color:#fff,stroke:#22D3EE
    style VALID fill:#78350F,color:#fff,stroke:#F59E0B
    style CRM fill:#1E293B,color:#fff,stroke:#64748B
    style DESK fill:#1E293B,color:#fff,stroke:#64748B
    style DRAFT fill:#1E293B,color:#fff,stroke:#64748B
    style APPROVAL fill:#065F46,color:#fff,stroke:#10B981
```

<details>
<summary>🧠 <b>AI, RAG & Knowledge Retrieval</b></summary>
<br>

The planned AI layer will explore:

- Large language model integrations
- Embeddings and semantic search
- Retrieval-augmented generation
- Document ingestion and chunking
- Context-aware response generation
- AI output evaluation

The objective is to provide relevant business context to
the language model instead of relying exclusively on its
pre-trained knowledge.

</details>

<details>
<summary>⚙️ <b>Orchestration & System Integration</b></summary>
<br>

The orchestration layer will coordinate communication
between the AI services and business applications.

- Tool and action selection
- API integrations
- Structured LLM outputs
- Workflow execution
- Error handling and validation
- Separation of AI and business logic

AI proposes actions. Application logic controls execution.

</details>

<details>
<summary>🔐 <b>Security & Engineering Principles</b></summary>
<br>

- Secure credential management
- Controlled access to business data
- Input and output validation
- Human review of customer-facing responses
- Modular and maintainable architecture
- Incremental development and testing
- Logging and traceability

The objective is to explore reliable AI engineering,
not unrestricted autonomous execution.

</details>

<details>
<summary>🗺️ <b>Development Roadmap</b></summary>
<br>

- [ ] Initialize NestJS and Python services
- [ ] Establish communication between services
- [ ] Implement initial LLM integration
- [ ] Connect Zoho Cliq
- [ ] Develop the orchestration layer
- [ ] Integrate Zoho CRM
- [ ] Integrate Zoho Desk
- [ ] Implement AI-generated support drafts
- [ ] Introduce embeddings and vector storage
- [ ] Implement RAG pipelines
- [ ] Introduce validation and access controls
- [ ] Implement testing and AI evaluation
- [ ] Containerize and deploy

</details>

### Planned Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nestjs,ts,python,fastapi,docker,github&theme=dark" />

<br><br>

![LLM](https://img.shields.io/badge/LLM_Integration-164E63?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-164E63?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings-164E63?style=flat-square)
![Vector Search](https://img.shields.io/badge/Vector_Search-164E63?style=flat-square)
![Orchestration](https://img.shields.io/badge/Orchestration-312E81?style=flat-square)

</div>

---

## 🛠️ My Engineering Toolbox

<div align="center">

### AI, Automation & Integration

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Zoho](https://img.shields.io/badge/Zoho-E42527?style=for-the-badge&logo=zoho&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

### Languages & Backend

<img src="https://skillicons.dev/icons?i=ts,js,nodejs,express,java,spring,maven&theme=dark" />

### Data & Databases

<img src="https://skillicons.dev/icons?i=mysql,mongodb,firebase&theme=dark" />

### Infrastructure & DevOps

<img src="https://skillicons.dev/icons?i=docker,github,githubactions,azure&theme=dark" />

<br><br>

![Coolify](https://img.shields.io/badge/Coolify-6366F1?style=flat-square)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white)
![Zoho Vault](https://img.shields.io/badge/Zoho_Vault-DC2626?style=flat-square)
![CI/CD](https://img.shields.io/badge/CI%2FCD-059669?style=flat-square)

### Frontend

<img src="https://skillicons.dev/icons?i=react,svelte,vite,tailwind,materialui,html,css&theme=dark" />

### Testing & Quality

<img src="https://skillicons.dev/icons?i=jest,vitest&theme=dark" />

<br><br>

![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-45A1FF?style=flat-square)
![API Testing](https://img.shields.io/badge/API_Testing-FF6C37?style=flat-square&logo=postman&logoColor=white)

</div>

<details>
<summary>🔍 <b>More than just technologies</b></summary>
<br>

**Software Engineering**

REST APIs, application architecture, authentication,
authorization, input validation and system integration.

**Automation**

Business process automation, workflow design,
CRM integrations and AI-assisted processes.

**Infrastructure**

Containerization, application hosting, deployment,
CI/CD pipelines and credential management.

**Quality Assurance**

Unit testing, integration testing, API testing,
version control and release workflows.

**Technical Leadership**

Technical standards, documentation, developer onboarding,
technology evaluation and internal process improvements.

</details>

---

## 🧬 Currently Leveling Up

<div align="center">

<img src="https://skillicons.dev/icons?i=python,nestjs,fastapi&theme=dark" />

<br><br>

*Expanding my engineering capabilities through hands-on
development and experimentation.*

</div>

<details>
<summary>🐍 <b>Python & AI Engineering</b></summary>
<br>

Rebuilding and expanding my Python skills with a focus on
AI services, data processing and LLM-powered applications.

</details>

<details>
<summary>🏗️ <b>NestJS & Modular Architecture</b></summary>
<br>

Exploring dependency injection, modular backend architecture,
service-oriented design and maintainable application structures.

</details>

<details>
<summary>🧠 <b>RAG & Vector Databases</b></summary>
<br>

Exploring embeddings, semantic search, knowledge retrieval,
document processing and context-aware AI applications.

</details>

<details>
<summary>🤖 <b>AI Orchestration & Reliability</b></summary>
<br>

Exploring tool calling, structured outputs, action validation,
AI evaluation and reliable integration with business systems.

</details>

---

## 📂 Project Archive

*A selection of projects from my software engineering journey.*

<details>
<summary>📦 <b>ShelfSense — Inventory Management Platform</b></summary>
<br>

![Type](https://img.shields.io/badge/Fullstack-312E81?style=flat-square)
![Focus](https://img.shields.io/badge/Business_Automation-0891B2?style=flat-square)

A fullstack business application designed to simplify
inventory management, supplier integrations and operational
insights.

**Highlights**

- Automated inventory tracking
- External supplier API integration
- Product and stock insights
- Cloud-hosted application architecture
- Automated testing and CI/CD

<img src="https://skillicons.dev/icons?i=react,js,java,spring,mysql,githubactions&theme=dark" />

<br><br>

[![Frontend](https://img.shields.io/badge/Frontend-Repository-181717?style=flat-square&logo=github)](https://github.com/Hovedopgave2024/ShelfSenseFE)
[![Backend](https://img.shields.io/badge/Backend-Repository-181717?style=flat-square&logo=github)](https://github.com/Hovedopgave2024/ShelfSenseBE)
[![Demo](https://img.shields.io/badge/Watch-Demo-FF0000?style=flat-square&logo=youtube)](https://youtu.be/rRe7J8pVUZM)

</details>

<details>
<summary>🤖 <b>OpskriftOasen — AI-Powered Application</b></summary>
<br>

![Type](https://img.shields.io/badge/Fullstack-312E81?style=flat-square)
![Focus](https://img.shields.io/badge/Generative_AI-6366F1?style=flat-square)

A fullstack application integrating the OpenAI API to
generate personalized recipes based on user-defined
requirements and preferences.

An early exploration of integrating generative AI into
traditional software applications.

<img src="https://skillicons.dev/icons?i=js,java,spring&theme=dark" />

<br><br>

[![Frontend](https://img.shields.io/badge/Frontend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/FE-OpskriftOasen)
[![Backend](https://img.shields.io/badge/Backend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/BE-OpskriftOasen)
[![Demo](https://img.shields.io/badge/Watch-Demo-FF0000?style=flat-square&logo=youtube)](https://youtu.be/KxUWM-JMhu4)

</details>

<details>
<summary>📊 <b>OrderProject — Business Data Integration</b></summary>
<br>

![Type](https://img.shields.io/badge/Business_Solution-312E81?style=flat-square)
![Focus](https://img.shields.io/badge/Data_Integration-0891B2?style=flat-square)

A business solution developed to consolidate orders
from multiple platforms and generate product and revenue
statistics.

Focused on transforming fragmented business data into
accessible operational insights.

<img src="https://skillicons.dev/icons?i=js,java&theme=dark" />

<br><br>

[![Frontend](https://img.shields.io/badge/Frontend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/OrderProject-FE)
[![Backend](https://img.shields.io/badge/Backend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/OrderProject-BE)
[![Overview](https://img.shields.io/badge/Project-Overview-059669?style=flat-square)](https://github.com/ProjektGruppe23/OrderProject-FE/blob/main/Project-view.pdf)

</details>

<details>
<summary>🌐 <b>SkillHub — Skill Sharing Platform</b></summary>
<br>

A fullstack JavaScript application connecting users
through shared skills, interests and learning opportunities.

<img src="https://skillicons.dev/icons?i=js,nodejs&theme=dark" />

<br><br>

[![Repository](https://img.shields.io/badge/View-Repository-181717?style=flat-square&logo=github)](https://github.com/PedroLorenzen/NodeJS/tree/main/eksamensprojekt/SkillHub)
[![Demo](https://img.shields.io/badge/Watch-Demo-FF0000?style=flat-square&logo=youtube)](https://youtu.be/aSVjHFs6QiY)

</details>

<details>
<summary>🌍 <b>Adventure Book — Mobile Application</b></summary>
<br>

A React Native application for planning adventures,
documenting experiences and sharing travel stories.

<img src="https://skillicons.dev/icons?i=react,js,firebase&theme=dark" />

<br><br>

[![Repository](https://img.shields.io/badge/View-Repository-181717?style=flat-square&logo=github)](https://github.com/PedroLorenzen/AppReactNative/tree/main/AdventureBook)
[![Demo](https://img.shields.io/badge/Watch-Demo-FF0000?style=flat-square&logo=youtube)](https://youtu.be/8Cmbv6tx5Zg)

</details>

<details>
<summary>🍿 <b>PopcornTime — Cinema Booking System</b></summary>
<br>

A fullstack application for managing cinema bookings,
authentication and ticket reservations.

<img src="https://skillicons.dev/icons?i=java,js&theme=dark" />

<br><br>

[![Frontend](https://img.shields.io/badge/Frontend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/FE-PopcornTime)
[![Backend](https://img.shields.io/badge/Backend-Repository-181717?style=flat-square&logo=github)](https://github.com/ProjektGruppe23/BE-PopcornTime)
[![Demo](https://img.shields.io/badge/Watch-Demo-FF0000?style=flat-square&logo=youtube)](https://youtu.be/Usj8HNdK8kU)

</details>

---

<div align="center">

## 💬 Let's Connect

Interested in AI, automation, software architecture
or building intelligent business solutions?

I'm always open to exchanging ideas and discussing
interesting technical challenges.

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/christian-pedro-fernandez-lorenzen-296151238/)
[![Email](https://img.shields.io/badge/Get_In_Touch-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white)](mailto:christianplorenzen@proton.me)

<br>

**Stay curious. Build things. Solve real problems.**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:312E81,100:6366F1&height=120&section=footer" />

</div>
