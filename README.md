# Feature Graveyard

**Find controls that look finished but do nothing.**

A user turns on Mute. The setting saves, survives a refresh, and the next digest arrives anyway.

## Try it in Codex

> $feature-graveyard Audit notification settings from the form through delivery. Which controls have no effect?

### Example result

**Disconnected** · `settings.js` persists `mute`, but `jobs.js` schedules by frequency alone and `send.js` always calls `mail()`.

**Prove it** · Save Mute, reload, then trigger a scheduled digest with a fake mailer. Expect zero messages. Repeat unmuted and expect one.

**Excluded** · The reset button is deliberately restricted to admins.

## How it works

Name a product area for a focused audit. The agent traces flags, permissions and downstream consumers before recommending cleanup. A TODO alone is insufficient evidence.

## Install

Clone this agent skill, then start a new Codex session in the project you want to inspect.

```sh
git clone https://github.com/SirLichDevCraft/feature-graveyard.git ~/.agents/skills/feature-graveyard
```

[Read the skill](SKILL.md) · [Pair with Blast Radius](https://github.com/SirLichDevCraft/blast-radius) · [Intent Translator](https://github.com/SirLichDevCraft/intent-translator)
