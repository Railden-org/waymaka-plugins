# Waymaka

Waymaka keeps your working life in one record: your profile, the jobs you save, how each job matches your profile and résumé, and your résumés and their versions. Your assistant reads the matches, tailors a résumé from what your profile shows, and saves each change as a new version you can restore. Waymaka scores and stores; it has no AI of its own, and when your assistant saves a résumé it refuses a number or name that the cited profile entries, your profile and the version it builds on do not state.

With your permission, your assistant can search public job listings, save and edit jobs, move jobs through your tracker, add or replace profile entries, import a résumé, remove lines from a draft, save a new résumé version, and write or update draft application materials. It can submit proposed changes for your review.

When you ask to share a saved job, your assistant can publish a copy of the posting at a permanent public link. Anyone with the link can read the copy, even after you delete the saved job. The shared copy contains only the job details and its original link. You handle sending messages or job applications, deleting saved jobs or accounts, making payments or changing plans, and managing workspace access.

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
