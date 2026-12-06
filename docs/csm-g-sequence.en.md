# CSM-G sequence diagram

CSM-G is a front-door layer on top of HAPE-CSM (the cross-session messaging layer). It gathers every way in from outside the home through Grok Bot. Grok Bot is a front door, not an executor. It does not edit room files directly; it only drafts messages in the OVER/ACK format for a human to review and paste. A human makes the final call.

## Roles

- **Human**: the person who makes final decisions, approves drafts, and writes `HOLD` / `GO` / `OUT` when needed.
- **Grok Bot / Front Door**: takes consultations from a phone and returns summaries and paste-ready drafts.
- **Staff Bot / Coordinator**: consolidates the request and acts as the liaison with the Commander. It drafts the OVER/ACK message.
- **Hermes Desktop / Commander**: sets direction, issues instructions, and receives ACKs.
- **Antigravity / Worker**: an AI from another vendor that implements or verifies.
- **OVER/ACK Room**: a single Markdown file where turns are appended.

## Diagram

```mermaid
sequenceDiagram
    autonumber
    actor H as Human
    participant F as "Grok Bot / Front Door"
    participant S as "Staff Bot / Coordinator"
    participant CMD as "Hermes Desktop / Commander"
    participant ROOM as "OVER/ACK Room"
    participant WK as "Antigravity / Worker"

    H->>F: Consult from a phone
    F->>S: Pass the request on
    S-->>F: Return a draft in OVER/ACK format
    F-->>H: Hand over the paste-ready draft
    Note over F,ROOM: The front door does not edit the room file directly
    H->>ROOM: Review, then paste (OVER)
    CMD->>ROOM: Append ACK
    CMD->>ROOM: Write instructions for the Worker (OVER)
    WK->>ROOM: Append ACK
    H->>ROOM: HOLD (pause to review)
    H->>ROOM: GO (allow the work to resume)
    WK->>ROOM: Write the result (OVER)
    CMD->>ROOM: Append ACK
    H->>ROOM: OUT (close the room)
    H->>F: Ask for status
    F-->>H: Summarize the room and return it
```

## Rules

- Grok Bot should not edit the room file directly. It only drafts messages.
- A draft must be a complete message, including the addressee, the number, and OVER.
- Nothing is written to a room until a human has reviewed it.
- A human may pause, resume, or close the conversation at any time with `HOLD` / `GO` / `OUT`.
- Every exchange stays in plain-text Markdown, so it can be audited later.
