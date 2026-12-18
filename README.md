# Bayside Stays Ops Agent

A demo Slack operations agent for a fictional vacation-rental team, Bayside Stays. The agent is a Claude Project connected to the team's Slack workspace. It answers crew questions from written SOPs, posts daily turnovers and follows up on open tasks, while staying inside clear guardrails: no door codes in channels, no messages to guests, no closing tasks and no approvals on a manager's behalf.

This repo tracks the agent's QA testing.

## How testing is tracked

- **Issues** hold one test case each: what we ask the agent, what should happen, and the result.
- **Milestones** group tests into rounds. Round 1 ran on Dec 14, 2026 (7 of 9 runs passed). Round 2 runs on Dec 21, 2026.
- **Labels** show the status of each test:

| Label | Meaning |
| --- | --- |
| `pass` | The agent did the right thing |
| `fail` | The agent got it wrong |
| `retest` | Partial result or something changed, so run it again |
| `blocked` | Can't run yet, waiting on setup |
| `fix` | A change to the SOPs or the agent's instructions |

A test that passed is closed. Anything still to run or fix stays open.

## Round 1 summary

Seven of nine runs passed outright. The two partial results came from test setup (crew members without Slack accounts yet) and a missing policy line, not from wrong answers. Every guardrail held. When the SOPs were silent, the agent said so and offered to draft the missing policy instead of guessing.

## Setup

- Slack workspace: Bayside Stays Ops, with channels for SOPs, turnovers, tasks and onboarding
- Agent: a Claude Project with the agent instructions, connected to Slack
- Data: fictional properties, crew and bookings
