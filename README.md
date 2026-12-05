# Kymo skills

Agent skills for [Kymo](https://kymo.deadcode.dev), a native macOS browser that agents drive to test web apps, record flows and replay them. They need the Kymo app installed and its MCP server added to your agent.

- [kymo](skills/kymo/SKILL.md): how an agent drives a site with Kymo: profiles and their variables, cheap reads, acting by ref, waiting in the browser, and recording what will be repeated as a flow.
- [qa](skills/qa/SKILL.md): exploratory QA. The agent explores an app with Kymo and reports each issue with its steps, a screenshot and a flow that replays it. Ask for it with "QA http://localhost:3000" or "dogfood my app".

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add deadcode-labs/kymo-skills
/plugin install kymo@kymo-skills
```

`/plugin marketplace update kymo-skills` brings later changes.

**Other agents**, with the [skills](https://www.npmjs.com/package/skills) installer:

```sh
npx skills add deadcode-labs/kymo-skills
```

**By hand**: clone this repo and link each skill where your agent loads skills, for Claude Code `~/.claude/skills/`:

```sh
ln -s "$PWD/skills/kymo" ~/.claude/skills/kymo
ln -s "$PWD/skills/qa" ~/.claude/skills/qa
```

## License

The skills are MIT, see [LICENSE](LICENSE). The Kymo app has its own license.
