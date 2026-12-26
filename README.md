# hk-hermes-team-setup

A [Hermes Agent](https://github.com/NousResearch/hermes-agent) skill that sets up an agent project, from one agent to ten: it asks what you want to build, shows the plan, builds it after approval and tests it with a real kanban card.

It replies in the language of your conversation (English by default).

> Early version: the commands were checked on a real setup, but the whole flow has not yet been run end to end.

| Path | Holds |
|---|---|
| `skills/hk-hermes-team-setup/SKILL.md` | interview, plan, setup, handoffs, verification |
| `skills/hk-hermes-team-setup/references/machine-prerequisites.md` | gateway service, Telegram, shared memory on a new machine |

## Install

On the machine that runs Hermes (needs Node.js):

```bash
npx skills add hketen/hk-hermes-team-setup --skill hk-hermes-team-setup -a hermes-agent -g
```

This installs into `~/.hermes/skills/`. To update later:

```bash
npx skills update hk-hermes-team-setup -g
```

Without Node.js:

```bash
git clone https://github.com/hketen/hk-hermes-team-setup
mkdir -p ~/.hermes/skills
cp -R hk-hermes-team-setup/skills/hk-hermes-team-setup ~/.hermes/skills/
```

Then, in a new chat: "Let's set up a new agent project."

## License

[MIT](LICENSE)
