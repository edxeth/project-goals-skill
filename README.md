# project-goals

`project-goals` helps you define success for a project or subsystem. It pairs each target with a check for unwanted side effects.

## Install

Run the [Skills CLI](https://skills.sh/docs/cli) in your project:

```sh
npx skills add edxeth/project-goals-skill
```

## Use it

Ask your agent:

> We want fewer failed imports without losing rows. How should we measure progress?

A lower failure rate means little if the importer silently drops bad rows. The agent can propose a weekly failure rate and a separate check that accounts for every input row.

You review proposed targets before the agent changes the project's goals.

## Related skills

You can use [`design-principles`](https://github.com/edxeth/design-principles-skill) and [`empirical-research`](https://github.com/edxeth/empirical-research-skill) separately.

[Lauren Tan's proposal](https://x.com/poteto/status/2137630422595231887) and [frankchu91's community implementation](https://github.com/frankchu91/elemental-agent-skills/blob/0f5c49a581be891b50426ff5b3d81a0001ae62b2/skills/project-goals/SKILL.md) inspired this skill.

[Skill instructions](skills/project-goals/SKILL.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)
