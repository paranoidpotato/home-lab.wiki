# Michelle Thorsell

Agent vs single feature
- Instead of "code this thing for me" it's "solve this problem for me"

Claude code is optimized for anthropic models -- similar to cursor but for those models. "enterprise first" designed for enticing corpos.

Claude code runs in all stages of the SDLC
1. Discover
1. Design
1. Build - most popular/common way to think about ai in development
1. Deploy
1. Support & scale

Other phases (intermediate is like mce servers/github actions) (advanced is more)

# Getting started intro 

- Model selection
  - Opus 4.7 (4.8 is latest) - most capable
  - another
  - Haiku - fastest
- Claude md
  - File you put in whatever dir you want to run claude in. forced readme file every time claude has to work in that dir. Structure, commands, style, etc… 
  - You can have claude write this file itself with an init command -- but doesn't get patterns or style guides. 
  - Keep them succinct "short and sweet". Don't give it too much. The more context it has the slower and off the rails it can be. Do this by putting the write files in the right place
  - User/ claude.md file is for personal preferences "be concise" etc… 
- Context plan mode 
  - Mcp - model context protocol
    - Connect ai to external tools -- jira/aws resources/analyze sentry errors without leaving the terminal
  - Curate context 
    - /context - visualize what's in the current context
    - /compact {instructions} - summarize current context, add the instructions you want to stay
    - /clear 
- Ide integration 
  - Hooks - Deterministic way you can configure 
    - Notifications - fire off a command and when a prompt asking for permissions comes up, it can fire off a notification to you. 
    - Use it for security things, and things like git hooks, shell command, etc…
  - Skills
    - Organization collection of files (always contain a md file)
    - Can have scripts, brand style guidelines and all of that. 
  - Subagents
    - Run multiple instances in parallel
 

- Context management strategies
  - More context -> more cost so manage context effectively
  - /context /clear /compact 
- When to use which feature
  - Claude.md - project context and instructions to prevent repeating
  - Skills - specialized task expertise that loads on demand and should persist across conversations
  - MCP - used to access external tools
  - Hooks - deterministic automation that must always run at specific events. 
- Claude code in github actions
  - Trigger edits to pull requests and issues by tagging @claude
  - Run /install-github-app from within claude code
- Parallel Claude
  - Feature A/tests/refactor/etc… - separate devs
- /cost will say how much $$ in a session


- Plugins
  - Share mcp servers, /commands, subagents, hooks, etc…
- Customize setup with these commands
  - /statusline - customize status line
  - /permissions - customize tool perms
  - /config - turn on notifications etc….
  - /add-dir - give access to more folders
  - /install-github-app - tags @claude on your PRs/issues on github