<div align="center">

<img src="https://github.com/user-attachments/assets/2e2dd02e-4098-463d-a89b-3a65f185f989" width="88" alt="">

# Let's Align

**Make sure Claude understands you before it starts**

Claude tells you what it thinks you're asking for, in its own words,<br>
and points out what doesn't add up. Work starts only when you say so.

[![License: MIT](https://img.shields.io/badge/license-MIT-7a4fd0?style=for-the-badge)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-7a4fd0?style=for-the-badge)](#install)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/V1N723QW1K)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/f4aaf4a4-8523-4717-9499-92a47db9fe8e">
  <img src="https://github.com/user-attachments/assets/ffd4046b-81be-40bf-b6af-f172fa2d9345" alt="Someone asks for an offline mode that is always up to date, with no syncing. Claude answers that all three can't be true, says what it suspects they mean, and asks the question that matters most.">
</picture>

<sub>A real reply, shortened. The <a href="#how-it-works">whole conversation</a> is below.</sub>

</div>

## Install

Paste this into Claude Code:

```
Install the Let's Align plugin for me: https://github.com/AlexHagemeister/lets-align
```

Then start a new session, and put `/align` in front of whatever is on your mind.

<details>
<summary><b>Install it yourself</b></summary>

**In the desktop app:** click **+** next to the prompt box, then Plugins. Choose Add marketplace, enter `AlexHagemeister/lets-align`, then choose Add plugin.

**In a terminal session of Claude Code:**

```
/plugin marketplace add AlexHagemeister/lets-align
/plugin install lets-align@lets-align
```

**Turn on updates.** They are off by default. In a terminal session, type `/plugin`, go to Marketplaces, choose `lets-align`, and turn on auto-update.

</details>

<details>
<summary><b>Make it your own</b></summary>

Let's Align is one text file, [`plugin/skills/align/SKILL.md`](plugin/skills/align/SKILL.md). To change how it works, skip the plugin, copy the `plugin/skills/align` folder into `~/.claude/skills/`, and edit your copy. It won't update itself, so your changes stay.

</details>

<details>
<summary><b>Steps for Claude</b></summary>

If someone gave you this page and asked you to install the plugin:

1. Run these two. `${CLAUDE_CODE_EXECPATH:-claude}` finds Claude Code even when `claude` isn't on the path, as in the desktop app.

   ```sh
   "${CLAUDE_CODE_EXECPATH:-claude}" plugin marketplace add AlexHagemeister/lets-align
   "${CLAUDE_CODE_EXECPATH:-claude}" plugin install lets-align@lets-align
   ```

2. Run `"${CLAUDE_CODE_EXECPATH:-claude}" plugin list`. It should show `lets-align@lets-align` as enabled. If a step failed, show them the error.
3. Tell them it is installed, that it starts working in their next new session, and that they use it by typing `/align` before a request. Automatic updates are off unless they turn them on, as described above.

</details>

## How it works

1. **You bring something.** A task, a decision, a half-formed idea.
2. **Claude says back what it understood,** in words specific enough to be wrong. It names anything that contradicts itself, and anything it doesn't understand yet.
3. **You correct it,** and it tries again, for as many rounds as it takes.
4. **You both agree, and Claude stops.** It doesn't roll into the work. You say when to start, or you walk away with a clearer idea.

Claude can agree on *what* you want and still think it won't work. It tells you that once, plainly, and the decision stays yours.

<details>
<summary><b>See a whole conversation</b></summary>

A real one, run with Claude Opus. Nothing is cut.

**You:** /align I want to add offline mode to my recipe app so people can cook without wifi. Everything should always be up to date, and it has to be simple, no sync stuff.

**Claude:**

> Here's the model I hold. Tell me where it's wrong.
>
> **What you're bringing:** a feature you want to build in an existing app, though I can't tell yet whether you want me to build it or just help shape it. Someone opens a recipe at home, loses signal or never had it in the kitchen, and can still cook from it start to finish.
>
> **What doesn't hold together:** offline, always up to date, and no sync can't all be literally true. A phone with no connection can't know a recipe changed an hour ago. And getting recipes onto the phone, then refreshing them later, is already a basic form of sync.
>
> I suspect you mean something softer by two of those phrases:
>
> - **"Always up to date"** means that whenever there's a connection, the app quietly fetches the latest. Offline, you see the version from the last time it was connected.
> - **"No sync stuff"** means no sync button, no conflict pop-ups, and no complicated merging code. It doesn't mean that nothing ever copies in the background.
>
> If that's right, the feature is a **read-only saved copy that refreshes itself when online**. I think that's achievable and can stay simple, because changes only flow one way, from server to phone.
>
> That simplicity depends on offline being for reading only. If people can also edit recipes, add notes, or tick off a shared shopping list offline, those changes have to be sent back and may clash with someone else's. That's the sync you're trying to avoid.
>
> **What I don't have a model of:**
>
> 1. **Is offline just for reading and cooking, or do people need to change things too?** This matters most.
> 2. **Which recipes should be available offline?** It could be everything, only saved ones, or only recently opened ones. With "recently opened", someone could be stuck offline with a recipe they never opened.
> 3. **What kind of app is it, web or native, and where do the recipes live now?** This affects how hard it is, but not what you're asking for.
>
> My guess is read-only, with saved and recently opened recipes available offline. Is that what you have in mind, or did you mean "always up to date" more strictly?

**You:** Yes, read-only. Saved recipes only, not recent ones. And I want your help shaping it, don't build anything.

**Claude:**

> Updated model:
>
> **The feature:** when someone saves a recipe, the whole thing, including photos, is stored on their device. With no connection, they can open any saved recipe and cook from it. Whenever the app is online, it quietly refreshes those copies. There's no sync button, no offline editing, and nothing to merge.
>
> **What offline doesn't cover:** recipes they haven't saved, even ones they were just looking at. The app should say so plainly ("Save recipes to use them offline") instead of showing a broken page. Saving and unsaving also need a connection, since those are changes too.
>
> **What you want from me:** help thinking it through. No code.
>
> **My view:** this holds together, and saved-only is a better rule than my guess because people can predict what they'll have. It has one weak spot: someone who doesn't know that saving means "available offline" will find out in a kitchen with no signal. So the save button has to make that clear.
>
> Two things I'm still assuming:
>
> 1. **"Always up to date" means as of the last time the app was online.** You didn't address this directly, and it's the one part of your original ask that has to give. Someone offline could cook from a version you've since corrected. Is that acceptable?
> 2. **Your app already has a way to save recipes.** If it does, everything people have already saved should become available offline too. If it doesn't, saving is a feature to shape in its own right, and this is bigger than it sounds.
>
> If both are right, we're aligned, and you can pick where to start shaping. I'd begin with what the save button promises.

</details>

## When to use it

- **Before a big task,** when a wrong guess would cost you an hour.
- **When you've been talking for a while** and want to know whether Claude is still with you.
- **When you only want to think out loud,** and don't want Claude to start building.

You can also just say *let's align* or *make sure you understand what I'm asking*. It's meant to stay out of the way the rest of the time.

**Some to try:**

```
/align I want to add offline mode to my recipe app so people can cook without wifi. Everything should always be up to date, and it has to be simple, no sync stuff.
```

```
/align I want my team to stop having so many meetings, thinking of a weekly meeting about it
```

```
let's align before you do anything: I want to rewrite our onboarding emails so they're shorter but also explain every feature
```

<details>
<summary><b>If something isn't working</b></summary>

- **`/align` isn't there:** start a new session. Plugins load when a session starts.
- **Another plugin or skill is also called `align`:** type `/lets-align:align` to get this one.
- **Claude starts working too soon,** or anything else is off: [open an issue](https://github.com/AlexHagemeister/lets-align/issues) and say what you typed and what happened.

</details>

## What's in it

Instructions for Claude, in [one file you can read in three minutes](plugin/skills/align/SKILL.md). There is no code, nothing runs in the background, and it adds no connections to other services.

## Support

Let's Align is free and open source. If it saves you from a wrong turn or two, you can [buy me a coffee](https://ko-fi.com/V1N723QW1K).

MIT license. Made by [Alex Hagemeister](https://alexhagemeister.dev), who also makes [Vault Editor](https://github.com/AlexHagemeister/vault-editor).
