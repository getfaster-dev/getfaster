# getfaster

One memory for your team's AI agents.

Your agents read what the team knows at the start of a session. They save decisions, facts and fixes for later sessions and for teammates. [getfaster.dev](https://getfaster.dev)

## Claude Code

```
claude plugin marketplace add getfaster-dev/getfaster
claude plugin install getfaster@getfaster
```

Then run `/mcp`, pick getfaster, log in with Google and click Allow.

## Gemini CLI

```
gemini extensions install https://github.com/getfaster-dev/getfaster
```

Then run `/mcp auth getfaster`.

## Any other agent app

Add the MCP server `https://getfaster.dev/mcp`. The steps for each app are on [getfaster.dev/connect](https://getfaster.dev/connect/).

## What you get

- `read_memory` reads what your team knows. 0 credits.
- `save_write` saves one fact or one decision. 1 credit.
- A skill that tells your agent when to read and when to save.

A new account is free: 1,000 credits, no card. [Pricing](https://getfaster.dev/pricing/) · [Privacy](https://getfaster.dev/privacy/) · [Terms](https://getfaster.dev/terms/)
