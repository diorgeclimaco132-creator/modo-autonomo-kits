---
name: ep-99-test
description: Functional agent workflow companion kit for "Test EN".
---

# Test EN

## Objective
Run the deterministic multi-agent workflow demonstrated in **ep-99-test**.

## Agent Roles
1. `trigger: Agendador`
2. `agent: Estrategista`
3. `tool: Executor`
4. `output: Aprovação`

## Execution Rules
1. Never store raw API keys or credentials inside prompts or client files.
2. Validate structured JSON outputs against strict schemas before running side effects.
3. Require explicit human approval before external publishing or destructive actions.

## Example Steps
```bash
$ node run-workflow.mjs --mode=safe
```

## Reference Repositories
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot)
