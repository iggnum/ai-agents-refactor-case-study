# Two refactors of customer service agents in n8n

[Português](README.md) · English

Dec 8, 2026 · Iggor Numata

In October 2026, six WhatsApp customer service workflows of a healthcare platform went into production with a new architecture. Conversation state moved out of the model's memory and into the database. I led the change with AI coding agents, through a phased process with independent review. On the dental line, I also refactored the entry flow, through a different process, described in its own section.

## Context and problem

The platform serves members of healthcare and dental plan operators over WhatsApp, with AI agents built in n8n. Since November 2025, it has handled more than 126,000 interactions and serves 21 operators. I am one of the engineers responsible for it.

The first refactor was on the healthcare line, whose clients include Rede Mais Saúde. Before it, the entry point was a single agent. It chose the path at every message, with 16 tools and a 21,380-character prompt. Conversation state lived in the conversation memory: the model had to remember which step the customer was in.

The menu, blocking rules and blocks with registration data were also written into the prompt. The goal of the refactor was to simplify routing: the entry point would do one job, sending the customer to the right subflow.

## Architecture before and after

```mermaid
flowchart TB
  subgraph before["Before"]
    direction LR
    m1["Customer message"] --> a1["Entry agent<br/>16 tools<br/>menu, blocking rules and registration data in the prompt<br/>state in conversation memory"]
    a1 --> f1["Tools and subflows"]
  end
  subgraph after["After"]
    direction LR
    m2["Customer message"] --> e2["Entry point reads the protocol status in the database"]
    e2 --> a2["Entry agent<br/>12 tools"]
    a2 --> s2["Subflow"]
    s2 --> r2["Writes its own status<br/>and returns the response envelope"]
  end
  before ~~~ after
```

In the new version, the entry point reads the protocol status in the database before calling the model. The subflows write their own status and return a single response envelope.

## Engineering decisions

Five rules guided the design. All of them were my decisions.

- **The model writes only what can vary.** Factual data is not a variable: the menu, blocking rules and registration data blocks left the prompt and became nodes in the flow.
- **No decisions by matching the customer's text.** Interpreting what the customer wrote is the LLM's job; the flow does not depend on writing patterns.
- **No new LLM calls.** When a fix called for an extra classifier, I chose an alternative with no additional model call.
- **Save registration data without an LLM.** The extractor that used a model to store member data was replaced by deterministic logic.
- **The agent still picks the initial path.** A separate deterministic router was evaluated and left out; the agent remains the router, with fewer tools.

## How AI agents were used

AI coding agents (Claude Code) wrote the change guides, the scripts, the documentation and the 274 commits in the repository. I chose among the options the agents presented, applied each change in n8n and led the tests. The project had no access to the n8n API: every change went through manual pasting and export.

The work followed a versioned spec (at version 17, 28 rules) and a cycle repeated for each workflow:

1. **Diagnosis.** One session per workflow surveys the current state and stops. Nothing is written before my approval.
2. **Review.** The proposal goes through a checklist; I approve or send it back.
3. **Change guide.** After approval, the agent writes the change node by node.
4. **Test.** The agent generates the test script; the first test blocks progress if it fails.
5. **Independent review.** Another AI session reviews the change guide and checks the md5 hash of each file before giving an opinion.

Three mechanisms supported verification:

- **A hash for each base file.** The pasting scripts stop if the file's md5 does not match the expected value.
- **Checkers with planted errors.** There are 43 verification scripts, several with a mode that plants an error and confirms it is detected. A single command runs the checkers in the standard round and fails if any stops catching its error.
- **Adversarial reviewers.** "Validator" and "skeptic" subagents reviewed the deliverables.

## What changed

The new version was merged into the test environment on Sep 22, 2026 and went into production on Oct 8, 2026 in the six workflows: entry point, appointment scheduling, exam scheduling, FAQ, member area and provider network lookup.

| Measure | Before | After |
|---|---|---|
| Where conversation state lives | Model conversation memory | Protocol status in the database |
| Tools attached to agents (6 workflows) | 44 | 39 |
| Entry agent tools | 16 | 12 |
| LLM extractors (6 workflows) | 2 | 1 |
| Entry agent prompt (characters) | 21,380 | 18,015 |
| Sum of agent prompts (6 workflows) (characters) | 76,650 | 104,560 |
| Functional nodes (6 workflows) | 238 | 264 |

These are structural measures, comparing the export before the change with the refactor version, at the end of the refactor branch in the flows repository (Oct 2, 2026), which went into production on Oct 8. The node count grew; the menu, blocking rules and data blocks left the prompt and became flow logic. The sum of prompts also grew; the entry prompt is the one that shrank.

## Limits and lessons

In November 2026, I measured production behavior on the healthcare line, in three windows of 15 to 16 days: before the merge, between the merge and going into production, and after it. No effect was measured. Handoffs to human agents went from 3.53% to 2.90% and then 3.72%; the satisfaction survey response rate, from 2.81% to 2.16% and 2.71%; messages per protocol, from 7.11 to 6.34 and 7.06. The refactor was structural, and this text does not present it as a gain.

Latency and cost per interaction had no baseline, and errors could not be measured because the data has no error marker.

What I would do differently:

- **Measure before changing.** Define production metrics and collect the baseline before the first change. Without it, errors, latency and cost per interaction have no before-and-after comparison.
- **Decide early how the change goes into production.** Replacing the cutover plan with a direct merge was decided on switchover day and discarded part of the work prepared for the cutover.
- **Plan for API rate limits in tests.** In one automated round, most failures came from the model provider's rate limit, not from the flow.
- **Give the adversarial reviewer a stopping criterion.** The skeptic subagent rejected nine rounds in a row; with no acceptance criterion, the cycle ended only by my decision.

What worked:

- Checking the file hash, rather than the text pasted into the conversation, made it possible to detect a review done on the wrong version.
- Separating who decides from who executes left a record of my choices among the options the agents presented.

## Second refactor: the dental line's entry flow

On the dental line, I refactored the entry flow with the same goal and a different process: moving routing out of the prompt and into the flow. The change covers both entry points of the line, the member's and the provider's (the dentist's).

In the new design, a switch reads the protocol status in the database and sends the message straight to the subflow in progress. A code node validates the envelope the subflow returns (status, sender and leaked error codes), and a second switch routes on the result. The flow calls the subflow; the agent is used only as the fallback. The FAQ became a branch of the switch.

The path is deterministic and can be tested without calling the model. A single checker runs 120 controls, each with a planted error it must reject, and a deterministic test bench of 58 cases runs without calling the model.

The new entry started serving on Nov 30, 2026, at both entry points. The switchover to the new flow was done by changing data in PostgreSQL. The refactor was completed on that date, with technical follow-ups recorded.

There is no operational baseline for this change: the working repository measures structure and deterministic behavior, not the conversations. For that reason, this section reports no result.

## Healthcare line stack

- **Flows and agents:** n8n, OpenAI gpt-4.1 and gpt-4.1-mini, JavaScript in code nodes.
- **Data:** PostgreSQL (protocol state, registration data), Redis.
- **Channel:** WhatsApp, through three integration providers.
- **Development:** Claude Code, Git, verification scripts in Python and JavaScript generated by the agents.
