# Offline Homestead Guides Agent Playbook

This is a platform-neutral version of the `offline-homestead-guides` skill. It is designed
for use with Claude, Claude Code, Cursor, OpenAI agents, or another agent
platform that supports reusable instructions.

## Trigger

Create and maintain compact, source-verified offline homesteading guides with self-contained instructions, local assets and optional verified copies on user-selected storage.

## Portability Notes

- Replace `<agent-config>` with the local configuration folder for the
  target agent platform.
- Replace `<workspace>` with the user's active project/workspace root.
- Treat slash commands and `$skill-name` references as invocation hints.
  If the target platform does not support slash commands, paste this
  playbook into the agent's custom instructions or project memory.
- Keep all original safety gates. Do not send messages, deploy, mutate
  production data, change permissions, or perform irreversible actions
  without explicit approval from the user.
- If a referenced connector or tool is not available in the target platform,
  stop and report the missing capability instead of simulating external
  actions.

## Instructions

# Offline Homestead Guides

Build the requested guide or bounded topic batch for an offline reader. Resolve
the subject, intended audience, region/conditions, available equipment, output
folder and optional backup destination from the user. No personal property,
external drive, library layout or existing permission is assumed.

## Prerequisites and invocation

Use authoritative research access for consequential claims, Markdown/file tools,
and an optional SVG renderer for diagrams. Work offline only from adequately
verified supplied sources; unavailable research remains an explicit limitation.

Example: `Use $offline-homestead-guides to prepare a winter tool-storage guide
for the equipment inventory I provide. Save a self-contained Markdown guide and
local diagrams in the selected folder. Do not buy supplies or copy to a drive.`

A guide request does not authorize completing an entire backlog, modifying other
storage, paid generation, contacting others or making purchases. Use only the
current task's chosen destinations. Preserve unrelated and unfinished work.

## Research and develop

1. Read existing topics and material before adding a guide. Distinguish a topic
   outline from a completed guide; keep a local index linking completed material.
2. Identify practical questions for every subtopic: situation assessment,
   materials, setup, supported steps, quantities/conditions, expected results,
   warning signs, troubleshooting, alternatives, maintenance and stopping points.
3. Research consequential, technical, medical, food-safety and changeable claims
   using current suitable primary sources, including the correct manufacturer
   instructions for equipment-specific steps. Verify local applicability.
4. Answer follow-on questions and risks, not just the obvious first step. Cover
   failure mechanisms, prevention, detection, delayed effects, resource limits
   and response only where reliable evidence supports them. Do not pad a fixed
   question/risk count or invent substitutions, measurements or property facts.
5. Separate verified methods, assumptions and unresolved questions. Explain the
   limits of self-reliance honestly; do not imply safety or survival is assured.
   Recommendations for training or assistance must not obscure practical limits
   when help or communication is unavailable.
6. Make the reader-facing guide self-contained: clear headings, steps, decision
   aids and necessary cautions. External links alone do not answer a question.
   Retain dated source/provenance notes in an accompanying research record so
   claims can be checked and maintained without cluttering operational steps.

## Illustrations and validation

Use compact local SVG diagrams when they improve understanding. Include labels,
orientation, sequence and supported measurements. Treat schematics as illustrative
when designs vary. Use generated or third-party images only with task authority,
rights checks and verification of factual accuracy. Never trust generated labels,
anatomy or measurements without inspection. Keep all required assets local and
link relatively; do not download large material without a concrete need/authority.

Review consequential claims against sources. Validate SVG syntax, render diagrams,
inspect legibility and verify links, completeness and actual sizes. State missing
sources, unanswered questions and equipment limits instead of hiding them behind
a completed status. Do not insert real people, property locations or account data
into reusable public examples.

## Optional copy and handoff

Only copy to an explicitly chosen backup destination. Capture relevant source and
destination baselines first; before writing, verify the destination still matches.
Copy just this task's files and indexes, retain unrelated content and compare
content hashes after copying. Reconcile independent edits rather than overwriting.

If backup storage is unavailable, finish safe local work and record the copy as
pending. A one-time verified copy is not continuous synchronization. Return guide
and asset paths, completed scope, source/validation limits, approximate size and
separate local-versus-copied verification. Keep private library bindings local.
