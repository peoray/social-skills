# Social Skills

Agent skills for writing on social media. Each skill does one job on one platform.

| Skill | What it does |
| --- | --- |
| [`linkedin-writer`](skills/linkedin-writer/SKILL.md) | Writes LinkedIn posts, suggests ideas and plans your week |

More platforms are planned.

## Install

You need [Node.js](https://nodejs.org) 22.20 or later. The skills are tested in Claude Code. The installer supports other agents too, and asks which ones you want.

```bash
npx skills add peoray/social-skills -g
```

`-g` makes the skills available in all your projects. Leave it out to install for the current project only.

To install a single skill, name it:

```bash
npx skills add peoray/social-skills --skill linkedin-writer -g
```

## LinkedIn Writer

Writes LinkedIn posts in the style LinkedIn creators use: a strong opening, short lines, a clear takeaway and an ending that invites replies.

Give it half a sentence and it gives you a post to paste. It won't invent clients, numbers or stories about you. If a detail is missing, it leaves a gap for you to fill.

### Use

Ask in your own words, or type `/linkedin-writer` first in Claude Code.

| You say | You get |
| --- | --- |
| "Write a LinkedIn post about launching before you're ready" | A finished post and two other openings |
| "What should I post on LinkedIn this week?" | Five ideas, each with an opening line |
| "Write my monthly update" and your notes | A build-in-public post with the wins, the hard parts and what's next |
| "Plan my week on LinkedIn" | Three to five posts mapped to days |
| "Make one like this" and a post you admire | A new post on your topic with a similar structure |
| "Make this more LinkedIn" and your draft | Your facts with a better opening, spacing and ending |

You can also ask for **light**, **medium** or **full LinkedIn**. Medium is the default. Full LinkedIn is as dramatic as it sounds.

### Example

You type:

> write me a linkedin post. we ran reddit ads for our app for 10 days, spent $300, got 140 clicks and 1 signup. the signup never came back

You get this, plus two other openings and a short list of things to check before posting:

```text
We spent $300 on Reddit ads and got 1 signup.

They never came back.

Here's how 10 days of ads for our app went:

→ $300 spent
→ 140 clicks, about $2.14 each
→ 1 signup
→ 0 active users

The ads did get people to click. But 139 of those 140 clicks didn't turn into a signup, and the one that did didn't stick.

I can't tell you Reddit ads don't work. This was one small test, and 140 clicks can't separate a bad channel from the wrong audience, a weak landing page or a product people don't need yet.

What I can say is that if we'd only looked at clicks, this would have seemed like a decent start.

A click means someone was curious. It doesn't mean they want what you built.

What did your first $300 in ads get you?
```

The numbers are made up for this example.

### Make it yours (optional)

The skill works without any setup. To give it real stories and preferences, save either of these on your computer:

- `~/.linkedin-writer/profile.md`: facts about you, stories you can use and topics to avoid. Start from the [template](skills/linkedin-writer/references/profile-template.md).
- `~/.linkedin-writer/inspiration.md`: posts and creators you want to learn from.

They sit outside the skill's folder, so updating the skill doesn't touch them. Don't commit them to a public repository.

### What it won't do

It doesn't publish, schedule, comment or send messages. You get a draft, and you decide what to post.

## Update

```bash
npx skills update linkedin-writer -g
```

See the [changelog](CHANGELOG.md) for what changed.

To stay on one version, install its tag:

```bash
npx skills add peoray/social-skills#v0.1.0 -g
```

## Remove

```bash
npx skills remove linkedin-writer -g
```

This leaves your `~/.linkedin-writer` files in place.

## Credits

The post shapes were informed by public posts from Mary-Esther Anele, Justin Welsh, Will Nelson, Charlotte Schmitt and Olohireme Ajai-Ikhile, reworded and adapted.

## License

[MIT](LICENSE)
