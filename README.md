# Lumexa for Claude

[Lumexa](https://lumexaai.com) turns an app idea into a plan (PRD), design options and a live app. This plugin connects Claude to Lumexa, so you can do all of that from a conversation:

- Start a new app from an idea or a document, and answer Lumexa's questions
- Read and change the plan, pick a design, and start the build
- Ask for changes to a built app, then publish or discard them
- See your projects, build progress and app versions

## Install

In Claude Code:

```
/plugin marketplace add LumexaAI/lumexa-claude-plugin
/plugin install lumexa@lumexa
```

On claude.ai or Claude Desktop you can also add Lumexa as a connector with this URL:

```
https://mcp.lumexaai.com/mcp
```

## Sign in

The first time Claude uses Lumexa, it opens the Lumexa sign-in page. Sign in with your Lumexa account and choose what Claude may do (view projects, edit plans, build, publish). Claude only sees your own projects.

You can disconnect at any time in Lumexa under **Settings → Connected apps**.

## What it costs

The plugin is free. Work in Lumexa uses your Lumexa plan: building an app needs a plan for that app, paid on a Stripe page that Lumexa links to. Keys and integrations are added in Lumexa itself, never through Claude.

## Links

- Guide and tool reference: https://lumexaai.com/en/docs/mcp
- Privacy policy: https://lumexaai.com/en/privacy
- Terms: https://lumexaai.com/en/terms
- Support: https://lumexaai.com/en/support
