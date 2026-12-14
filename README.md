# React Basics

A guided, hands-on course for learning the React concepts you need to build applications on your own.

It is made for beginner QA engineers who already know a programming language such as Java but are new to JavaScript, TypeScript, and React.

## How it works

This repository does not contain a finished application. You build it lesson by lesson, together with an AI coding agent that acts as a tutor:

1. The agent explains one concept and relates it to what you know from Java.
2. It shows a minimal example and gives you a small exercise.
3. You write the code.
4. The agent reviews it and gives hints, without writing the solution for you.
5. You move on when the concept is clear.

The agent prepares the boilerplate (configuration, CSS, skeleton files). You write the code that belongs to the concept being learned.

## Prerequisites

- [Node.js](https://nodejs.org/) (current LTS or newer) and npm
- A code editor, for example VS Code
- An AI coding agent that reads `AGENTS.md`, `CLAUDE.md`, or `.github/copilot-instructions.md` (Claude Code, GitHub Copilot, and similar)
- Basic HTML and CSS

## Getting started

The repository starts with documentation only. The React project is created in lesson 0, as the first guided step.

1. Open the folder in your editor.
2. Start your AI agent and ask it to begin:

   ```
   Start lesson 0
   ```

3. Follow the agent's steps. To continue in a later session, ask for the next lesson; the agent finds it in the curriculum checklist.

After lesson 0 you will have the usual commands:

```bash
npm install
npm run dev
```

## Curriculum

| # | Lesson |
|---|---|
| 0 | Setup: Node, npm, Vite, project structure |
| 1 | Modern JavaScript for Java developers |
| 2 | TypeScript essentials |
| 3 | JSX and rendering |
| 4 | Components and composition |
| 5 | Props |
| 6 | Events |
| 7 | State (`useState`) |
| 8 | Conditional rendering |
| 9 | Lists and keys |
| 10 | Forms and controlled inputs |
| 11 | Lifting state up |
| 12 | `useEffect` |
| 13 | Fetching data |
| 14 | `useRef` |
| 15 | Context |
| 16 | `useReducer` |
| 17 | Custom hooks |

Each lesson is a small, independent exercise in its own folder under `src/lessons/`.

The detailed requirements, the progress checklist, and a glossary of React terms are in [docs/requirements.md](docs/requirements.md) (in Romanian).

Routing, automated testing, and state management libraries are not covered.

## Tech stack

React, TypeScript, Vite, npm, and plain CSS.

## Repository layout

```
AGENTS.md                         # conventions and instructions for AI agents
CLAUDE.md                         # points to AGENTS.md
.github/copilot-instructions.md   # points to AGENTS.md
docs/requirements.md              # requirements, curriculum, glossary (Romanian)
src/lessons/                      # one folder per lesson (created as you progress)
```

## For agents and contributors

All conventions are in [AGENTS.md](AGENTS.md). Change them there only; the other instruction files are references to it.
