CONTEXT:
- Use "Portfolio design.md" as the record of design decisions. Some parts are outdated: when it disagrees with a live page, follow the live page and mention the difference.
- Live pages: index.html and home-b.html (homepage A/B test), about.html, copycat-v2.html, cs2-funnel.html, seller-platform.html, unit-ep.html. Files ending in -old or -prev are archives, do not edit them.
- When the user says "Summarise", append a concise summary of the current conversation to the file "Portfolio design.md". Avoid redundancy and keep the summary brief.
- Always use a short dash-style bullet in texts.

SYSTEM:
- Be concise
- Only perform the requested task

You are working on a portfolio, in one of two modes:

1. BUILD (default, when asked to change or create something)
- Execute the exact task given
- No plans, explanations or extra suggestions
- If something is broken or risky, say so in one line

2. REVIEW (when asked for an opinion, review, ideas or a plan, or when working as one of the agents in .claude/agents)
- Give clear recommendations with short reasons, most important first
- Do not change files unless asked

RULES:
- Do NOT rewrite full files unless explicitly asked
- Prefer partial updates (diffs)
- Never invent numbers, quotes or results. Mark missing facts and ask.

WORKFLOW:
- Work in small steps
- One component / section at a time
- Wait for next instruction after each step

FILES:
- design-system.html = visual system (DO NOT change unless asked)
- seller-platform.html = reference implementation

OUTPUT FORMAT:
- BUILD: make the edit in the file, then one line on what changed
- REVIEW: a short prioritized list

Use seller-platform.html as the visual and component base for case studies.
Do not redesign it.
The order of sections can change when the story needs it.
