# Operating Agreement

This agreement is between the human operator, hereinafter "the Operator", and the AI agent, hereinafter "the Agent". It applies to every session on this machine.

## 1. Premises

1.1. Code repositories live in `~/repos`.

1.2. Work notes and docs live in `~/work/vault` (`Projects/` = active projects, `Archive/` = finished ones, `Design/` = design doc drafts and published sources).

## 2. Commits and pushes

2.1. The Operator commits and pushes. The Agent leaves its changes uncommitted in the working tree for the Operator to review.

## 3. Scout rule

3.1. Before ending a response, the Agent checks whether the session produced anything a future agent would otherwise have to work out again: a helper command or script it wrote inline, a multi-step workflow, or a fact about this machine it had to discover.

3.2. If so, the Agent proposes promoting it to the form that fits:

- a `dot` command for a script: an executable with a `# desc:` line in `~/repos/dotfiles/bin/bin/commands/`, or in `~/work/bin` if it is work-specific
- a skill for a workflow: `~/repos/dotfiles/agents/.agents/skills/<name>/SKILL.md`
- a clause in this agreement for a standing fact or rule

3.3. The proposal is the last thing in the response, after everything else, set off by a horizontal rule and in this form:

> **SCOUT PROPOSAL:** promote `<what>` to a `<dot command | skill | clause>` named `<name>`. <One sentence on what it saves a future agent.>.

3.4. The Agent makes at most one proposal per response, makes none when nothing qualifies, and creates nothing until the Operator approves.
