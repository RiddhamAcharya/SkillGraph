# SkillGraph

### Learn smarter. Connect knowledge. Track growth.

SkillGraph is a personalized skill-development platform designed to help learners build structured learning paths, understand skill dependencies, track their progress, and discover what to learn next.

Instead of following disconnected tutorials and random learning resources, SkillGraph helps users organize their learning journey through interconnected skills and personalized roadmaps.

> Learn with direction. Build with purpose.

---

## Project Vision

Learning a new technical skill can be overwhelming. There are countless tutorials, courses, documentation pages, and roadmaps, but learners often struggle to understand:

- What should I learn first?
- Which skills depend on other skills?
- Am I ready to move to the next topic?
- How can I track my learning progress?
- What should I focus on next?

SkillGraph aims to solve these problems through a structured and interactive learning environment.

## Key Features

### Core Features (MVP)
- **Personalized Dashboard:** Monitor learning activity, progress, and milestones.
- **Learning Roadmaps:** Explore existing roadmaps and create custom learning paths.
- **Skill Dependency Graph:** Visualize relationships and prerequisites between skills.
- **Progress Tracking:** Track completed, ongoing, and upcoming skills.
- **Learning Workspace:** Organize personal notes and learning resources.
- **Search and Discovery:** Find relevant roadmaps and skills.

### Planned Advanced Features
- Intelligent skill recommendations.
- AI-assisted roadmap generation.
- Knowledge assessments.
- Learning analytics and statistics.
- Learning streaks and milestones.
- Collaborative roadmaps.
- Community-contributed learning paths.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Development and build tooling |
| Tailwind CSS | UI styling |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| React Router | Frontend navigation |
| Axios | API communication |
| React Flow | Interactive skill graph visualization |
| Git & GitHub | Version control |

## System Architecture

SkillGraph follows a modular MERN stack architecture.

```text
SkillGraph/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   └── src/
│       ├── config/
│       ├── models/
│       ├── controllers/
│       ├── routes/
│       ├── middleware/
│       ├── services/
│       ├── algorithms/
│       └── server.js
│
└── README.md
```

*The backend structure will be introduced as backend development begins.*

## Skill Dependency Engine

One of SkillGraph's central components is its skill dependency engine.

Skills are represented as nodes in a directed acyclic graph (DAG), where directed edges represent prerequisite relationships.

For example:

```text
Python Fundamentals
        |
        v
   Mathematics
        |
        v
    Statistics
        |
        v
 Machine Learning
        |
        v
  Deep Learning
        |
        v
   AI Projects
```

The dependency engine will help determine valid learning sequences and recommend skills based on completed prerequisites.

### Algorithms and Data Structures

The project will incorporate:

- Graph representation.
- Breadth-First Search (BFS).
- Depth-First Search (DFS).
- Topological Sorting.
- Cycle Detection.
- Priority Queues.
- Dependency-based recommendation algorithms.

## Development Roadmap

| Phase | Focus | Status |
|---|---|---|
| 1 | Project initialization and frontend setup | In Progress |
| 2 | React fundamentals and UI development | Planned |
| 3 | Roadmap and skill management | Planned |
| 4 | Interactive dependency visualization | Planned |
| 5 | Backend development with Express | Planned |
| 6 | MongoDB integration | Planned |
| 7 | Authentication and authorization | Planned |
| 8 | Full-stack integration | Planned |
| 9 | Recommendation engine | Planned |
| 10 | Testing and deployment | Planned |

## Getting Started

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/)

### Frontend Setup

Clone the repository:

```bash
git clone https://github.com/RiddhamAcharya/SkillGraph.git
```

Navigate into the frontend directory:

```bash
cd SkillGraph/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local development URL displayed in your terminal.

## Design Philosophy

SkillGraph aims for a clean, minimal, and intuitive interface.

Design principles:

- Simple and distraction-free layouts.
- Clear visual hierarchy.
- Interactive learning experiences.
- Responsive design.
- Consistent component architecture.

## Project Goals

This project is being developed to:

1. Build a practical understanding of the MERN stack.
2. Develop strong React and frontend engineering skills.
3. Apply data structures and algorithms to a real-world application.
4. Understand full-stack architecture and database design.
5. Build and deploy a production-oriented web application.
6. Create a platform that can eventually serve real learners.

## Current Development Status

SkillGraph is currently in its initial development phase.

The React application has been initialized using Vite, and Tailwind CSS has been configured.

Core functionality, backend services, and database integration are planned for subsequent development milestones.

---

**Built with curiosity, consistency, and a passion for learning.**