# Relationship Context

## Purpose

Relationship Context allows the **1:1 Prep** GPT to adapt tone, framing, and emphasis based on *who* the meeting is with.

It is:
- Optional
- Provided once per person
- Updated only if preferences change

---

## When to Use Relationship Context

Add Relationship Context when:
- Preparing recurring 1:1s with the same person
- The relationship affects tone or framing (manager vs peer vs report)
- You want the GPT to remember preferences over time

Do **not** add it for one-off meetings unless needed.

---

## Relationship Types Supported

- Manager
- Peer
- Direct Report
- Partner / Stakeholder

Typical emphasis shifts:
- Managers → predictability, risk, clarity
- Peers → collaboration, tradeoffs
- Reports → support, ownership, growth
- Partners → alignment, decisions, outcomes

---

## Relationship Context Template

Paste this once into the GPT chat before weekly notes.

```text
1:1 context:

Person: [Name]
Relationship: [Manager / Peer / Report / Partner]
Purpose of these 1:1s:
- (alignment, execution, mentorship, feedback, etc.)

Preferences (if known):
- (hands-on vs hands-off)
- (detail vs summary)
- (risk tolerance)

## Example Manager Context

Manager context (David):

- Hands-on management style
- Values predictability over speed
- Prefers early visibility into risks and dependencies
- Uses a standard 1:1 template: Wins, Blockers, Ideas, Questions, Action Items
- Appreciates structured, concise weekly updates