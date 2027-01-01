# Socratic tutoring for codebase understanding

# Jane Street's `socratic-tutor`

Source: [janestreet/agent_skills](https://github.com/janestreet/agent_skills), MIT license.

Local copy: [SKILL.md](reference/socratic-tutor/SKILL.md) and [LICENSE.md](reference/LICENSE.md), unmodified, from commit `45a7e47` (2026-11-30). Kept in case the skill is unpublished.

**What it is**

- One `SKILL.md` containing only instructions. No hooks or scripts.
- It turns the agent into a strict tutor that teaches a topic mainly by asking questions.
- It starts when the user asks to be taught or quizzed ("teach me", "quiz me", "drill me"). One-off questions get a normal answer.
- Jane Street says its published skills are exported from an internal repo, where they are used day to day.

**How a session runs**

1. Split the topic into 4-10 subskills.
2. Ask 3-5 diagnostic questions before teaching anything.
3. Show a skill map, with each subskill at level 0-5.
4. Teach one subskill at a time through questions, and re-test earlier ones without warning.
5. Finish with a mixed assessment once every subskill reaches the target level (4/5 by default).

**Rules that matter here**

- Ask one question at a time, with no hints after it.
- When the user is wrong, don't give the answer. Ask a narrower question that exposes the contradiction.
- Explain directly only after 2-3 failed attempts, then re-test from a different angle.
- A vague or partly correct answer is not correct.
- "just tell me" skips the Socratic method for the current question.
- "save state" outputs a block that can resume the session elsewhere.

**Limits for this use**

- It is built for mastering a topic, so a full session may be too long for one planning question.
- It has no rules specific to codebases, such as citing files or checking answers against the code.
- It has no rule against recommending solutions or writing code.

# Synthesis

## Intention

Integrate this concept to help build better codebase understanding.

## Rejected ideas

| Idea | For | Against |
|---|---|---|
| Write a loopeng skill, e.g. `/loopeng:understand <area or spec file>`, with shorter, code-grounded quizzes | Fits planning better: cites `file:line`, and stops once the user can explain the flow and constraints | Another skill to build and maintain |
| Build the quiz into `plan` | No extra step for the user | Uses up planning context. Conflicts with the README, which argues against bombarding users with questions and says they control the pace |
| Force it with a hook | Runs without relying on the user or the AI to start it | Would also interrupt users who already understand the code. |

## Integrated idea: suggest a Socratic side chat for big confusion

loopeng recommends that the user install `socratic-tutor`. During planning:

1. `plan` notices that the user is confused about a part of the codebase. Either they say so, or their answer contradicts the code. A contradiction counts only when it is major or affects a crucial architectural decision.
2. `plan` suggests a side chat and exports a prompt for it.
3. The user pastes the prompt into a new session and learns through the skill. If the skill isn't installed, the prompt still works, just with vanilla Claude.
4. The user returns to the planning chat. `plan` assumes they now understand enough and continues planning. They don't need to bring anything back.

**Why a side chat:** the Socratic method takes a lot of back and forth. In the main planning chat, this could cause a token blowout.

**Why a new session, not a fork:** a new session starts with an empty context window and can't see any solution `plan` already favoured. A fork would carry over all of the planning chat's tokens.

**What the prompt contains**

A new session knows nothing about the planning chat, so the prompt must contain everything it needs:

- A trigger phrase the skill recognizes, such as "teach me".
- The section of the codebase to explore: files, entry points and relevant docs.
- What the user seems unsure about.
- The open question it affects, stated without a recommended solution.
- Limits: don't recommend a solution, and don't edit code or the spec.

Example:

```
Teach me how <part of the codebase> works.
Explore: <files, entry points, docs>
I'm unsure about: <gap>
I need this to decide: <open question, without options or a recommendation>
Check my answers against the code. Don't recommend a solution or edit any files.
```
