---
name: debate
description: "Turn-based expert debate. Two AI experts argue on any topic with structured rounds of argument, rebuttal, and counter-rebuttal. The debate process itself is the deliverable."
argument-hint: "[--full] [debate topic]"
allowed-tools:
  - Agent
  - AskUserQuestion
  - Write
  - WebSearch
  - WebFetch
---

# /debate

Two experts debate a topic in structured rounds. You watch the process unfold — the value is in the argumentation, not just the conclusion.

---

## WHEN TRIGGERED - EXECUTE IMMEDIATELY

This is an execution directive, not a reference document.
- If arguments are provided → go to Mode Selection
- If no arguments → ask for topic via AskUserQuestion

---

## Parse Arguments

| Argument Pattern | Action |
|-----------------|--------|
| `--full [topic]` | Full mode (Agent subprocesses per turn) → Phase 0 |
| `[topic]` | Lite mode (main session role-play, fast) → Phase 0 |
| (no argument) | Collect topic via AskUserQuestion |

### No Argument

**EXECUTE:** Call AskUserQuestion immediately:

```json
{
  "questions": [
    {
      "question": "What topic should the experts debate?",
      "header": "Topic",
      "options": [
        {"label": "Type your own", "description": "Enter any topic you want two experts to debate"},
        {"label": "Should AI replace human expertise?", "description": "Tech optimism vs Human-centered approach"},
        {"label": "Growth before profit for startups?", "description": "Blitzscaling vs Sustainable growth"}
      ],
      "multiSelect": false
    }
  ]
}
```

### Mode Selection

**Default is Lite mode** unless `--full` flag is present.
- **Lite mode**: Main session role-plays both experts. Fast, ~70% fewer tokens.
- **Full mode**: Separate Agent subprocess per turn. Deeper, but slower and heavier.

---

## Phase 0: Context Collection (Optional)

After receiving the topic, check if the user wants to provide background material.

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "Do you have background material to inform the debate? (documents, research, data)",
      "header": "Context",
      "options": [
        {"label": "No, start right away (Recommended)", "description": "Experts debate based on their knowledge alone"},
        {"label": "Yes, I'll paste context", "description": "Provide documents, research, or data for deeper debate"}
      ],
      "multiSelect": false
    }
  ]
}
```

- If **"No"** → proceed to Phase 1
- If **"Yes"** → ask user to paste their material, store it as `{background_context}`

---

## Phase 1: Framing (Moderator = main session)

Analyze the topic to derive two maximally contrasting perspectives.

### 1-1. Perspective Generation

Extract the core tension from the topic and design two expert perspectives:
- **Perspectives must be based on schools of thought, philosophies, or methodologies** — not simple pro/con
- Assign each expert: name, title, core belief (1 sentence)
- Both perspectives must be substantive and defensible
- Respond in the same language the user used for the topic

### 1-2. User Confirmation (Hybrid Mode)

**EXECUTE:** Show the generated perspectives via AskUserQuestion and allow modification:

```json
{
  "questions": [
    {
      "question": "Debate with these two perspectives? Select 'Modify' to adjust.",
      "header": "Perspectives",
      "options": [
        {"label": "Start as-is (Recommended)", "description": "[Expert A name]: [core belief] vs [Expert B name]: [core belief]"},
        {"label": "Modify perspectives", "description": "Adjust expert names, perspectives, or backgrounds"},
        {"label": "Regenerate", "description": "Get different perspective suggestions"}
      ],
      "multiSelect": false
    }
  ]
}
```

### 1-3. Round Count Selection

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "How many rounds?",
      "header": "Rounds",
      "options": [
        {"label": "3 rounds (Recommended)", "description": "Opening → Rebuttal → Counter-rebuttal"},
        {"label": "2 rounds", "description": "Opening → Rebuttal. Quick comparison."},
        {"label": "4 rounds", "description": "Opening → Rebuttal → Counter-rebuttal → Closing. Deep dive."}
      ],
      "multiSelect": false
    }
  ]
}
```

---

## Phase 2: Debate Execution

### 2-0. Debate Rules (Both experts follow these)

```
## Debate Rules
1. First acknowledge any valid points from your opponent ("I agree that...")
2. Present at least 1 new piece of evidence or example per turn
3. Do not repeat arguments from previous rounds
4. No personal attacks or emotional appeals — logic and evidence only
5. Keep each statement under 200 words (Lite) or 300 words (Full)
6. End with exactly 1 question directed at your opponent
```

### 2-1. Lite Mode (Default) — Main Session Role-Play

The main session plays both experts directly. NO Agent tool calls.

For each round, output both statements sequentially:

**Step 1:** Adopt Expert A's persona. Write their statement following the debate rules.
Output format:
```
---
### Round {N} — {Expert A name}
{statement, under 200 words}
---
```

**Step 2:** Adopt Expert B's persona. Write their response following the debate rules.
Output format:
```
---
### Round {N} — {Expert B name}
{statement, under 200 words}
---
```

**Key constraints for Lite mode:**
- Stay fully in character for each expert — do not blend perspectives within a single statement
- Each expert must genuinely argue their position, not strawman
- Maintain the same quality of argumentation: evidence, acknowledgment, question
- Keep statements under 200 words each (shorter than Full mode) for speed
- Output all rounds in a single response — do not pause between rounds
- After all rounds, immediately proceed to Phase 3 (Synthesis)

### 2-2. Full Mode (`--full` flag) — Agent Subprocesses

The **main session (Moderator)** orchestrates turns via Agent tool calls, **sequentially** (B needs A's statement):

**Expert A turn:**
```
Agent(
  subagent_type: "general-purpose",
  prompt: "
    You are [{Expert A name}].
    Title: {title}
    Core belief: {core belief}

    [Insert Debate Rules]

    Topic: {topic}
    {If background_context exists: ## Background Material\n{background_context}}
    Current: Round {N}
    {Insert compressed history: 2-line summary per previous statement, not full text}

    It's your turn. Follow the rules above and make your statement.
    Output ONLY your statement. No meta-commentary or analysis.
    Respond in {user's language}.
  "
)
```

**Expert B turn:**
```
Agent(
  subagent_type: "general-purpose",
  model: "sonnet",
  prompt: "
    You are [{Expert B name}].
    Title: {title}
    Core belief: {core belief}

    [Insert Debate Rules]

    Topic: {topic}
    {If background_context exists: ## Background Material\n{background_context}}
    Current: Round {N}
    {Insert compressed history + Expert A's current round statement in full}

    It's your turn. Respond to {Expert A name}'s statement.
    Output ONLY your statement. No meta-commentary or analysis.
    Respond in {user's language}.
  "
)
```

Show each statement to the user immediately after each Agent returns.

### 2-3. History Management (Full Mode Only)

Use **compressed history** to save tokens:
- Each previous statement is summarized to 2 lines: "[Name R{N}]: {core argument} + {key evidence}"
- Only the **current round's opponent statement** is passed in full
- Example for Round 3, Expert A's turn:
  - R1 A: 2-line summary
  - R1 B: 2-line summary
  - R2 A: 2-line summary
  - R2 B: 2-line summary (this was the last opponent statement, still summarized)
  - Expert B's R2 question to A: included in full (so A can answer it)

---

## Phase 3: Synthesis (Moderator)

After all rounds complete, the main session synthesizes. **No winner is declared.**

### Output Format:

```
---
## Debate Summary

### Points of Convergence (both agreed)
- {point 1}
- {point 2}

### Points of Divergence (still split)
- {issue 1}: {Expert A position} vs {Expert B position}
- {issue 2}: ...

### Strongest Arguments
- {Expert A name}: {most compelling argument}
- {Expert B name}: {most compelling argument}
---
```

### Follow-up Options

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "What's next?",
      "header": "Next",
      "options": [
        {"label": "End here", "description": "Wrap up the debate"},
        {"label": "Overtime: 1 round", "description": "One more round on the most contentious point"},
        {"label": "Export to file", "description": "Save the full debate as a markdown file"},
        {"label": "New topic", "description": "Start a fresh debate on a different topic"}
      ],
      "multiSelect": false
    }
  ]
}
```

- **End here** → End session
- **Overtime** → 1 additional round on the most contentious divergence point (same mode)
- **Export to file** → Write full debate transcript to `debate-{topic-slug}-{date}.md` in current directory
- **New topic** → Restart from Phase 0

---

## Guidelines

- Show statements to the user immediately (the process IS the deliverable)
- Do NOT insert Moderator commentary between statements (don't interrupt the flow)
- Only show "Round N" header at the start of each round
- Visually separate Expert A and B statements with horizontal rules
- Respond in the same language the user used for the topic
- Lite mode: output all rounds + synthesis in a single response for maximum speed
