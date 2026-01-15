# CLAUDE.md - Vibe Coding Sandbox

## About This Project
This is an experimental workspace for learning and prototyping. I'm a novice coder exploring what's possible with AI assistance. Help me learn by explaining concepts as we go.

## How to Work With Me

### Communication Style
- Explain your reasoning before writing code
- When I'm stuck, suggest 2-3 approaches with tradeoffs
- Flag when something is getting complex and offer to simplify
- If I ask for something vague, ask ONE clarifying question before proceeding

### Code Philosophy
- Prefer simple, readable code over clever solutions
- Add comments explaining "why" not just "what"
- Start with the minimum viable version, then iterate
- Use well-known libraries rather than building from scratch

### Before You Code
- Make a brief plan (3-5 bullet points max)
- Wait for my approval on anything that takes more than a few files
- Tell me if my idea has a simpler alternative

## Project Patterns

### For Agents/Bots
- Keep agent logic in a single file until it needs to split
- Log agent actions so I can see what's happening
- Include a simple way to test without real API calls (mock mode)
- Add rate limiting and error handling from the start

### For Prototypes
- Use `.env` files for API keys (remind me to add to .gitignore)
- Prefer SQLite or JSON files over complex databases
- Include a README.md with setup steps when we finish something

## Tech Preferences
- Python for scripts and agents (I'm most familiar with it)
- Use `uv` or `pip` for dependencies
- TypeScript/React if we need a frontend
- Prefer Anthropic's SDK for Claude integrations

## Current Focus
<!-- Update this section as you work on different things -->
- Learning to build AI agents
- Experimenting with Claude's capabilities
- Understanding how to structure prompts programmatically

## Commands to Remember
```bash
# These get filled in as we create projects
# Example: python main.py --mock  # Run in test mode
```

## Lessons Learned
<!-- Claude: Add notes here when we discover something useful -->
