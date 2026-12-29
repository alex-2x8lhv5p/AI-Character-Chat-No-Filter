# AI Character Chat, No Filter

Write your own character, chat in full sentences instead of dodged answers, and get pictures along the way. Adults only.

> **What this is:** a guide to 18+ character chat on [Joi AI](https://dchai.in/g/github.com/sn), a browser platform for AI companions, plus a self-hosted route.
> **What this is not:** a Character.AI product, jailbreak or mod. It is not affiliated with Character.AI, and the only code here is a small prompt builder that prints text. Last checked: December 2026.

## What "no filter" means here

General-purpose character apps are built for a wide audience, so grown-up scenes get cut off. A platform made for adults starts from a different place: the 18+ conversation is part of the product.

| | General character apps | An 18+ platform |
| --- | --- | --- |
| Romance and adult themes | Usually blocked or softened | Allowed on Premium, between adults |
| Pictures in the chat | Rare | Ask for one in the same chat |
| Hard limits | Yes | Yes: no minors, no real people without consent |

No filter does not mean no rules. The limits in the last row apply everywhere, and they should.

## Write a character that stays in character

Most "the bot forgot who it is" problems come from a thin description. Four short lines do more than a page of backstory:

| Line | Question it answers | Example |
| --- | --- | --- |
| Who | Age, job, one contradiction | "Mara, 34, a night-shift radio host who hates small talk." |
| Voice | How they sound | "Dry, slow, answers a question with a question." |
| Want | What they are after in the scene | "Wants to find out why you called the station." |
| Line in the sand | What they will not do | "Never apologises first." |

`--template card` prints a card in this shape. Paste it into the personality field and rewrite what does not fit.

## Start in the browser

1. [Open Joi AI](https://dchai.in/g/github.com/sn) and sign up (18+).
2. Go to **Create AI**; pick gender, realistic or anime style, and the look.
3. Paste your four lines as the personality.
4. Open with a situation, not with "hi": `--template opener` has a few.
5. Ask for a picture once the scene has a place and an outfit.

## Keep a long chat on track

| Problem | What to type |
| --- | --- |
| Replies get short | "Answer in three or four sentences and describe what you are doing." |
| Out of character | "Stay as Mara. She would never say that." |
| The scene stalls | "Something interrupts us. Decide what." |
| Too fast | "Slow down. We are still at the bar." |

## Self-hosted route

- [SillyTavern](https://github.com/SillyTavern/SillyTavern): chat front end with character cards and lorebooks.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) or [Ollama](https://github.com/ollama/ollama): run a local language model behind it.

You get full control and privacy, and you pay with setup time and a decent GPU.

<div align="center">

**[Open Joi AI →](https://dchai.in/g/github.com/sn)**

</div>

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py --template card
python prompt_builder.py --template opener -n 3
python prompt_builder.py --list
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## Cost of the hosted route

Free account with limits. Premium is about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026), with roughly 1,000 to 1,500 Neurons a month for pictures and videos; extra packs start at about $9.99 for 500 Neurons.

## FAQ

<details>
<summary><b>Is this Character.AI without the filter?</b></summary>

No. It is a separate platform, and this repository has no connection to Character.AI.
</details>

<details>
<summary><b>Can I bring my character over?</b></summary>

Copy your own description text into the creator and adjust it. There is no import tool here.
</details>

<details>
<summary><b>Can I chat as a character from a show?</b></summary>

Write an original one. Existing characters belong to their owners, and many are underage, which is never allowed.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with Character.AI or any other chat app. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.
