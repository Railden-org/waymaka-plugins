# Waymaka

Waymaka keeps your working life in one record: your profile, the jobs you save, how each job matches your profile and résumé, and your résumés and their versions. Your assistant reads the matches, tailors a résumé from what your profile shows, and saves each change as a new version you can restore. Waymaka scores and stores; it has no AI of its own, and when your assistant saves a résumé it refuses a number or name that the cited profile entries, your profile and the version it builds on do not state.

## Add it

In Claude, ChatGPT or another assistant that supports remote MCP connectors, add a custom connector at `https://api.waymaka.com/mcp` and sign in when prompted. In Claude Code, from the directory that holds this README, add the marketplace and install the plugin:

```sh
claude plugin marketplace add "$(pwd)"
claude plugin install waymaka@waymaka-prod
```

The plugin holds only configuration and the Waymaka skill: the address of the MCP server and how to sign in to it. It runs nothing on your computer.

## Pages

- [Documentation](https://waymaka.com/agents/)
- [Privacy policy](https://waymaka.com/privacy/)
- [Terms](https://waymaka.com/terms/)
- [Support](https://waymaka.com/support/)
