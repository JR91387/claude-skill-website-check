<img alt="website-check: a laptop being checked with a stethoscope" src=".github/brand/banner.jpg">

Checks a public website the way a visitor would see it: loading, accessibility, code, images, screen sizes and link previews. You get a short list of problems, worst first, and it fixes the ones you approve if you have the source code.

## Install

Copy `SKILL.md` into a folder named after the skill, inside your AI tool's skills folder. For Claude Code:

```bash
mkdir -p ~/.claude/skills/website-check
cp SKILL.md ~/.claude/skills/website-check/SKILL.md
```

Start a new session to pick it up.

## Use

Type `/website-check`, or ask for what it does in plain words.

## License

[MIT](LICENSE)
