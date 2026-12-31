<img alt="website-check: a laptop being checked with a stethoscope" src=".github/brand/banner.jpg">

Checks a public website the way a visitor would see it: loading, accessibility, code, images, screen sizes and link previews. You get a short list of problems, worst first, and it fixes the ones you approve if you have the source code.

## Example

The names and numbers here are made up.

**You:** `/website-check https://toolshed.example`

> The site loads, but one photo is broken for everyone except the person who built it. I checked 5 pages in Chrome and Safari at 4 screen sizes.
>
> | Page | Problem | Fix |
> |---|---|---|
> | Home | The main photo points to `localhost`, so visitors see a gap | Use the published image address |
> | Borrow | The Tab key jumps from Name to Submit and skips the date | Put the fields in reading order |
> | All pages | Light gray text is hard to read: 2.6 to 1 contrast, and it needs 4.5 | Darken the gray once, in the shared template |
> | Tools | The price table runs off the side on phones | Let the table stack on small screens |
> | Tools | 11 photos have no alt text | Describe each tool |
> | All pages | Shared links show no picture or summary | Add a link preview to the template |
>
> **Skipped:** 46 individual tool pages. They share one layout, and I checked one of them.
>
> **Design idea, not a fix:** the Borrow button could sit higher on phones.
>
> Which of these should I fix?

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
