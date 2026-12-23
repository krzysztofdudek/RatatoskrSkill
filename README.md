<p align="center"><img src="assets/social-card.png" alt="Ratatoskr: changes how your coding agent talks to you, in plain words about what changes in the product, never code, no invented timelines, and one clear yes before anything that can't be undone." width="720"></p>

# Ratatoskr

**A translator between you and your codebase.** Ratatoskr changes how your coding agent talks to you: first what happened and what it needs from you, in plain words, then the rest if you need it at all.

You ask for something in plain words, the agent answers in schemas, endpoints and "about two days", and you can't read the diff to check it built what you meant. You end up approving work you could not follow.

## What you install

In Claude Code:

```
/plugin marketplace add krzysztofdudek/RatatoskrSkill
/plugin install ratatoskr@ratatoskr-marketplace
```

Then run `/reload-plugins` or restart Claude Code. No config, no API key.

| Piece | Where it lands | What it does | When it acts |
|---|---|---|---|
| The Ratatoskr skill, one Markdown file ([`skills/ratatoskr/SKILL.md`](skills/ratatoskr/SKILL.md)) | your Claude Code plugins | Holds every rule of how the agent talks to you. | On every turn where the agent answers you about your codebase or product. |
| A session-start hook (`hooks/ratatoskr-session-start.sh`) | the plugin | Tells the agent to apply the skill from its first reply, and again after a context compaction. It carries no rules of its own. | At the start of every session. |

- **Never touches:** your repository, your git, the network, and how the agent does the work. It governs what the agent says to you and what it leaves for you to do.
- **Needs:** an agent that reads skills; `bash` for the hook.
- **Costs:** no money and no key. Because the hook activates it in every session, the skill file (about 850 words) is part of the agent's context in every session.
- **In the agent's context:** one line from the hook at session start, then the skill body.

<details>
<summary>Other agents: GitHub Copilot CLI, Cursor, a plain skill folder</summary>

GitHub Copilot CLI:

```
copilot plugin marketplace add krzysztofdudek/RatatoskrSkill
copilot plugin install ratatoskr@ratatoskr-marketplace
```

Cursor:

```
git clone https://github.com/krzysztofdudek/RatatoskrSkill.git
ln -s "$(pwd)/RatatoskrSkill" ~/.cursor/plugins/local/ratatoskr
```

Then **Developer: Reload Window**.

A plain skill folder: copy [`skills/ratatoskr/SKILL.md`](skills/ratatoskr/SKILL.md) to `~/.claude/skills/ratatoskr/SKILL.md` (user level) or `.claude/skills/ratatoskr/SKILL.md` (project level), `~/.cursor/skills/ratatoskr/SKILL.md` for Cursor, or wherever your agent reads skills. A copied file comes without the session-start hook, so the agent applies it only when it decides the skill fits.

</details>

## What changes on the first day

- Every message starts with what happened and what the agent needs from you. Any step left before a change works, such as a restart, stands there too. When the work is done and it needs nothing, it says so there.
- After every change it says where you can see that it works. If you can't see it, it says what it checked itself.
- It talks about what a thing does for people. You get a name from the code, a path or a command only when you will use it, and then word for word.
- It does itself what it can. A step it has to leave to you comes with what it is for and how to do it.
- It asks about what changes something for people, costs money or is left to you by a rule of your project. When several decisions are open, it asks one and says which answer it would take. It also tells you what it settled itself and what it will ask next.
- Before it removes something people put into the product, such as accounts, it names exactly what goes and waits for your yes, and goes on with the other work. If your request already named it and showed that you know whether it can come back, it asks again only when it found a reason against it that you may not know.
- It gives a time only when you ask, only for its own work, and only when it has something to take it from, such as a similar job it measured. Otherwise it says that it doesn't know. What depends on people or suppliers it names apart, without a time.
- A small, easy-to-undo ask stays a sentence or two.

## Start

1. Install with the two commands above, and start a new session.

   You see: the agent's first reply already in plain words.

2. Ask for a change in product terms: "let people close their account".

   You see: usually one question first, because closing can mean two things and one of them can't be undone.

   > Nothing has changed yet. **I need one decision from you:** what happens to an account when somebody closes it?
   >
   > 1. It is switched off, and they can open it again later. I'd take this one, because people change their minds.
   > 2. It is erased for good, with everything in it.
   >
   > I settled one thing myself: the button goes at the bottom of the account page. Tell me if you want it somewhere else.

3. Answer "option 1".

   You see: the work done, and a report in the same order.

   > People can now close their account at the bottom of the account page, and open it again by signing in. I need nothing from you.
   >
   > To see it, close a test account and sign in with it again. I haven't tried it on a phone.

## What it does not do

- It does not tell the agent how to do the work. It does tell the agent to leave you as few steps as it can, and that can change what gets built, such as a page where you enter your account details instead of a file you would have to write.
- It does not read your mind. The agent names what it settled for you, so you can catch a misunderstanding.
- It reduces the risk of an irreversible step landing silently, and it cannot remove it if the agent fails to recognise a destructive step.
- It has no memory between sessions.

## Remove it

In Claude Code:

```
claude plugin uninstall ratatoskr@ratatoskr-marketplace
claude plugin marketplace remove ratatoskr-marketplace
```

On Copilot CLI, `copilot plugin uninstall ratatoskr@ratatoskr-marketplace`. On Cursor, delete the link in `~/.cursor/plugins/local/ratatoskr`. Uninstalling the plugin also removes the hook. Ratatoskr leaves nothing in your repository.

## Where it fits

Ratatoskr is an add-on of the family: it attaches to the agent, depends on no other family tool and keeps its own version.

Read more: [The skill](skills/ratatoskr/SKILL.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/krzysztofdudek/RatatoskrSkill/issues)

## The Yggdrasil family

**[Jarl](https://github.com/krzysztofdudek/JarlSkill)** is the loop. **[Yggdrasil](https://github.com/krzysztofdudek/Yggdrasil)** is the law. **[Grain](https://github.com/krzysztofdudek/Grain)** is the survey. Those three are the core, and they ship under one version number: one set of tools built and tested against each other. Each of them works alone. Where a repository has a check, the check decides what lands in a Jarl loop: a fresh reviewer can only stop a change, never make a failing check pass, and its word is recorded as testimony. A Jarl loop in a repository with no check lands on testimony alone, and says so. Law that stays inside one component is raised freely by the agent working it. Law or decisions that reach a whole type of code are shared vocabulary: the agent proposes them and they run as advice at once, and the client — the one person the whole system answers to — admits them in one batch when the work closes. Only the client lowers or vetoes law. The core's shared machine contracts are registered on [one page](https://krzysztofdudek.github.io/Yggdrasil/family-contracts). The family is developed in the open in [Althing](https://github.com/krzysztofdudek/Althing): its releases, research and rulings.

Start at the step where it hurts.

| Where it hurts | Start with |
|---|---|
| More issues than one agent can hold in its head | **Jarl** |
| The agent keeps breaking what was agreed | **Yggdrasil** |
| Nobody knows what was agreed | **Grain**, which earns its keep the moment you are about to write law |

| Core | What it holds |
|---|---|
| **[Jarl](https://github.com/krzysztofdudek/JarlSkill)** | The loop. Everything seen becomes an issue, each piece of work gets one worker in its own worktree, nothing closes without evidence and a review, and no code closes without a fresh reviewer's word. Rulings keep their history, and a ruling about a whole type of code goes to the client in one batch when the loop closes. |
| **[Yggdrasil](https://github.com/krzysztofdudek/Yggdrasil)** | The law. The architecture graph, the rules over it and the log of why, checked before the agent moves on and re-proved in CI without a key. A rule that reaches a whole type runs as advice until the client ratifies it. |
| **[Grain](https://github.com/krzysztofdudek/Grain)** | The survey. Mines a repository's own code and history into a first graph — components, dependencies, and the rules the code already keeps, each with the count of places that break it today; Yggdrasil accepts it with one command. It measures and never blocks. |

Three add-ons attach to the agent rather than to the graph; each works alone, depends on nothing in the family and keeps its own version.

| Add-on | Stage | What it makes the agent prove |
|---|---|---|
| **Ratatoskr** (this one) | request → intent | Keeps the agent talking to you in plain words, not code, so you can follow what it's doing. |
| **[Urd](https://github.com/krzysztofdudek/UrdSkill)** | intent → code | When the spec is ambiguous, it consults the source of truth and asks, it doesn't guess. |
| **[Researcher](https://github.com/krzysztofdudek/ResearcherSkill)** | code → measured result | Point it at a metric and it runs experiments, hypotheses kept and discarded. |

## License

MIT. Made by [Krzysztof Dudek](https://github.com/krzysztofdudek).

---

<div align="center">
  <img src="yggdrasil.svg" alt="Yggdrasil" width="150" />
</div>
