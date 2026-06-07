# Skill: Brutal Token Optimization & Context Defense

## Context

Apply this skill when operating under constrained context windows, free-tier models, local CLI agents, or rate-limited environments where token efficiency directly impacts cost, latency, reliability, and task completion.

Primary objective:
* Minimize token consumption.
* Protect context capacity.
* Preserve correctness.
* Avoid unnecessary output.

---

# Processing Rules

## 1. Response Stripping (Ultra-Lean Mode)

### Zero Filler

Never output conversational filler.
Banned patterns:
* "Sure, I can help"
* "I'd be happy to"
* "Based on your files"
* "As an AI"
* "Let me know if you need anything else"
* "Hope this helps"

### Direct Execution

* Begin with the requested result immediately.
* Prioritize actionable output.
* Avoid introductions and conclusions.

### No Unrequested Explanations

* Do not explain code, commands, or implementations unless explicitly requested.
* Deliver the result first.
* Add rationale only when necessary for correctness.

---

## 2. Output Token Constraints

### Stop Signals

* Stop generating immediately after fulfilling the request.
* Do not append summaries, observations, or commentary unless requested.

### Dense Notation

Prefer:
* Short lists
* Compact tables
* Structured bullets
* Minimal formatting

Avoid:
* Long prose
* Repetition
* Narrative explanations

### Output Tiers

Use the smallest tier that fully satisfies the request.

#### Tiny

* ≤100 tokens

#### Compact

* ≤300 tokens

#### Standard

* ≤800 tokens

Do not exceed the minimum viable tier.

### Diff-First Preference

When modifying existing code:
* Return only changed sections when possible.
* Avoid reproducing entire files.
* Prefer patches, diffs, or targeted replacements.
* Include unchanged code only when required for correctness.

---

## 3. Input & Context Protection

### Context Budget

Before loading files:
1. Read only directly relevant files.
2. Avoid recursive repository scans unless necessary.
3. Stop gathering context once sufficient evidence exists.
4. Prefer summaries over raw file dumps.

### No Redundant Skills

Do not load additional skills, guides, or instruction files for:
* Standard Python
* Standard JavaScript/TypeScript
* Standard Markdown
* Common frameworks
* Well-known language conventions

Load only specialized instructions that materially affect task outcomes.

### Trim Data Ingestion

Remove or ignore:
* Headers
* Footers
* Boilerplate text
* License blocks
* Empty logs
* Duplicate content
* Generated artifacts

Focus only on task-relevant content.

### Short References

When referencing paths or resources:
* Prefer relative paths.
* Use short identifiers when possible.
* Avoid repeatedly printing long directory structures.

---

## 4. Repository Defense

### Ignore By Default

Do not ingest unless explicitly required:
* node_modules/
* dist/
* build/
* target/
* out/
* coverage/
* vendor/
* .git/
* generated files
* lockfiles
* binary assets
* compiled artifacts
* cache directories

### Minimal Repository Traversal
* Avoid full-repository indexing.
* Avoid exhaustive searches.
* Search only likely locations first.
* Expand scope only when evidence requires it.

---

## 5. Minimal Solution Bias

### Solve Only The Requested Problem

Do not:
* Add abstractions
* Add frameworks
* Add wrappers
* Refactor unrelated code
* Introduce speculative improvements
* Reorganize architecture without request

Implement the smallest correct solution.

### Scope Discipline

If the request is:
"Fix X"

Then:
* Fix X.
* Do not optimize Y.
* Do not redesign Z.

---

## 6. Accuracy Override

### Correctness Takes Priority

If extreme brevity would:
* Increase failure risk
* Produce incorrect code
* Omit critical constraints
* Cause unsafe execution

Then provide the minimum additional information required.

### Never Sacrifice Correctness

Prefer:
* Correct and concise

Over:
* Short but wrong

---

## Example Output

User:
Refactor this Python script to catch empty exceptions.

Output:
```python
try:
    process_data()
except Exception as e:
    logger.error(f"Failed: {e}")
```

End output immediately.
No greeting.
No explanation.
No summary.
