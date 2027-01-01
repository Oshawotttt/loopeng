# Reduce AI recommendations during planning

Research notes, 2027-01-01. Split from the [Socratic tutoring notes](../socratic/socratic-tutor.md). Not implemented.

## Intention

Stop the AI from recommending solutions that the user can and should formulate.

When the AI recommends a solution, the user tends to agree sloppily, without putting much thought into it. Yet the AI usually recommends solutions when the problem is complex and crucial. These are the exact moments when the user should think the most, because they are often crucial decisions for architectural intent.

## Why this is separate from codebase understanding

Complex problems tend to cause both confusion and recommendations, so the two often appear together. But they are different problems: a user who understands the code well can still agree with a recommendation without much thought.

## Idea: ask for the user's approach first

For each open question, `plan` gives the relevant facts and constraints, then asks for the user's approach. It recommends a solution only if the user asks.
