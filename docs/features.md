# What Toneweave can do

Toneweave writes reply drafts for an email you received. Paste the email, write in one line how you want to reply,
and press ⌘↵. It never sends email: you copy the draft you like into your mail app.

![Pasting an email, writing a direction, turning on two decorations and generating two reply drafts](images/demo.gif)

- [Say how you want to reply in your own words](#say-how-you-want-to-reply-in-your-own-words)
- [Get up to three drafts side by side](#get-up-to-three-drafts-side-by-side)
- [Add your fixed phrases with one click](#add-your-fixed-phrases-with-one-click)
- [Turn keigo and greetings on or off](#turn-keigo-and-greetings-on-or-off)
- [Pick up where you left off](#pick-up-where-you-left-off)
- [Use any OpenAI-compatible model, including a local one](#use-any-openai-compatible-model-including-a-local-one)
- [Write replies from the terminal](#write-replies-from-the-terminal)

## Say how you want to reply in your own words

![The email on the left, the direction "decline politely and keep the door open" in the middle, and two reply drafts on the right](images/reply-drafts.png)

The window has three columns: the email you received, your options, and the drafts. In **Direction** you write what
you want to say, such as 「やんわり断りつつ、次の機会につなげたい」 (decline politely, but keep the door open),
or click one of the suggestions under the field.
**Tone** adds a preset such as polite, casual, short or enthusiastic. The presets are written in the config file, so
you can add your own.

```yaml
preset_prompts:
  - name: 丁寧に
    prompt: 礼儀正しく、落ち着いた丁寧な文体で返信する。
```

Toneweave is told not to make up facts, promises, dates or names that are not in the email or your direction.

## Get up to three drafts side by side

Choose 1, 2 or 3 under **Replies** (the picture in the section above has two). Each draft has a subject line, the body, a short label for its tone, and a
**Copy** button. Every result is also saved as a text file in `~/.config/toneweave/results/`.

## Add your fixed phrases with one click

![The Replies, Decorations and Greeting options, with "お世話: みなと工房" and "署名を付ける" turned on](images/decorations.png)

**Decorations** are toggle buttons for instructions you give again and again: the first line with your company
name, your signature, and so on. Every button that is on is applied to every draft, and it wins over the tone and
the greeting settings. Buttons in the same `group` turn each other off, so you can keep one opening line per
company.

```yaml
decorations:
  - title: "お世話: みなと工房"
    context: "返信の冒頭に「いつもお世話になっております。みなと工房の山田です。」を入れる"
    group: opening
  - title: "署名を付ける"
    context: "返信の最後に「みなと工房 山田 太郎」という署名を入れる"
```

## Turn keigo and greetings on or off

![With "Greeting and keigo" off and the short tone, the draft has no set greeting and ends with the signature from a decoration](images/greeting-off.png)

**Greeting and keigo** on: respectful Japanese (keigo) with an opening and a closing line. The wording of the opening
and closing is set in the config file. Off: no set phrases and plain, natural language, for a coworker or a friend.

## Pick up where you left off

![After a restart, the window shows the same email, options and drafts, with "Restored your previous draft" at the bottom](images/restored-draft.png)

What you are working on (the email, the options and the drafts) is saved as you type, and comes back the next time
you open Toneweave, even after a crash. **New → Clear** removes it.

## Use any OpenAI-compatible model, including a local one

By default Toneweave uses the OpenAI API with your API key. With `ai.provider: openai-compatible` and `ai.base_url`
you can use another service or a model on your own machine; a local server on `localhost` may run without a key.
The model has to support JSON Schema output. The key can also come from a password manager through
`config_override_command`, for example `op read ...`.

```yaml
ai:
  provider: openai-compatible
  model: my-local-model
  base_url: http://127.0.0.1:8080/v1
```

The email is sent only when you press **Generate**, and only to the service you set.

## Write replies from the terminal

![toneweave reply reading an email from a file and printing a draft](images/cli-reply.png)

The same app is a command. It reads the email from standard input (or the clipboard with `--clipboard`) and uses
the same presets and decorations:

```bash
pbpaste | toneweave reply -d "やんわり断りつつ、次の機会につなげたい" -p 丁寧に -D "お世話: みなと工房"
toneweave reply --clipboard -g off
```
