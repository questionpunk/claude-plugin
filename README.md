# QuestionPunk for Claude

Turn a brief into a survey, import an existing questionnaire, or set up a text or voice interview. You can also create quizzes and group signups, review drafts, manage live studies, plan and run usability tests, and analyze responses.

## Connect in Claude

On the web or in Claude Desktop, open the [QuestionPunk connector](https://claude.ai/directory/connectors/questionpunk), add it and sign in with your own QuestionPunk account. If your workspace restricts connectors, ask its administrator to enable QuestionPunk. The connector supplies the hosted tools. The plugin adds the workflows in this package.

## Install in Claude Code

From the QuestionPunk marketplace, run these commands in Claude Code.

```text
/plugin marketplace add questionpunk/claude-plugin
/plugin install questionpunk@questionpunk
```

To try an unpacked copy instead, start `claude --plugin-dir /absolute/path/to/questionpunk`. Use `/mcp` to sign in, then ask “Which QuestionPunk account am I using?” If Claude cannot find your studies, check the account and permissions before making changes.

Version 1.3.0 uses hosted servers. `questionpunk` connects through OAuth at `https://app.questionpunk.com/api/v1`. Before sign-in, `questionpunk-start` at `https://mcp.questionpunk.com/start` can turn a draft into a guest link. Anyone with that link can see the draft, so keep sensitive details out. No local server or API key is needed.

## Try it

- “Import this questionnaire word for word and flag any branching you could not reproduce. Keep it unpublished.”
- “Draft a five-minute voice interview about why customers cancel. Show me the recording settings and estimated cost.”
- “Plan three tasks for testing the checkout. Stop before payment. Show me the plan before running anything.”
- “Compare completed responses by segment, give the sample sizes and include two supporting quotes.”

Saving requires write access. Results require `responses:read`. Publish only when you want a live participant link. AI walkthroughs and voice interviews can use credits. Open export links in your signed-in browser. Disconnect in QuestionPunk under **Settings → Integrations → Connected apps**.

[Setup](https://mcp.questionpunk.com/docs) · [Support](https://www.questionpunk.com/support) · [Privacy and terms](https://www.questionpunk.com/legal)

The plugin is proprietary. See the [QuestionPunk terms](https://www.questionpunk.com/legal).

## Connection for this build

MCP endpoint: https://app.questionpunk.com/api/v1

QuestionPunk: https://app.questionpunk.com
