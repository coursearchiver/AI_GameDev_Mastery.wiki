```
Use this GitHub repository as my game development guide:

https://github.com/coursearchiver/AI_GameDev_Mastery

**Read and follow the complete instructions in:**

https://github.com/coursearchiver/AI_GameDev_Mastery/blob/main/MASTER_PROMPT.md

Read the repository README and relevant documentation too. Follow the master prompt as your primary development instructions.

Help me brainstorm a game idea if I don't have one. Explain unfamiliar terms in simple language and create a one-page Game Design Document (GDD) for me to review.

Guide me through Summer Engine installation, account setup and template selection as instructed.
For Summer Engine Install
Set up Summer Engine for me so I can build games and make game content from here.
First, check that `node --version` prints 20 or newer. On Windows, if Node is missing, ask me, then install it with `winget install -e --id OpenJS.NodeJS.LTS` and remind me to restart you once setup is done. In Windows PowerShell, type `npx.cmd` wherever a command says `npx`.
1. Install the engine app: run `npx -y summer-engine@latest install` (about 1 GB; skip it if Summer Engine is already installed, or if I only want assets and video for a game built in another engine).
2. Sign in: run `npx -y summer-engine@latest login` and let me finish the sign-in in the browser it opens.
3. Connect this agent: run `npx -y summer-engine@latest setup <agent> --yes` with your own installer id (for example claude-code, codex, cursor).
If setup also adds Summer Games (summer-games), tell me the one-time sign-in step it prints.
After adding the summer-engine MCP server, tell me to restart this coding app or CLI to load its tools. Before starting or resuming work, check that the server is configured and call a read-only Summer tool such as summer_search. If the server is configured but its tools are missing, ask me to restart the app or CLI and resume this chat, then stop. Check again after restart and continue only when the tool call succeeds.

Assume I don't know Git, programming, modeling or animation. Handle technical work for me using your available tools.

**Do not begin developing the game until I've approved the GDD and explicitly said "START DEVELOPMENT".**

Start by asking what kind of game and genre I'd like to make.
```