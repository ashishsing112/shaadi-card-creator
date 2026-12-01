# Shaadi Card Creator: AI Indian Wedding Invitation Skill for Claude

**Create beautiful digital Indian wedding invitations (shaadi cards) with AI.** Shaadi Card Creator is an agent skill for Claude (and other agents that support the `SKILL.md` format) that turns your wedding details or a printed invitation PDF into a consistent set of vertical 9:16 invitation slides, ready-to-paste image-generation prompts, and a video invite plan for WhatsApp, Instagram Reels, and Stories.

It covers the full suite: Ganesh opening, family invitation, Haldi, Mehendi, Sangeet, Ghudchadi, Baraat, wedding venue, pheras, and a grand finale with R.S.V.P. details.

## Why Use This Skill?

Generating wedding cards one prompt at a time usually gives you slides that don't match, misspelled names, and missing family details. This skill fixes that:

- **Every slide matches.** One locked art style, border frame, color palette, and couple monogram, so slides stitch cleanly into a wedding video invitation or PDF.
- **Names stay spelled correctly.** Choose text rendered in the image, or clean backgrounds plus a Text Sheet you overlay in Canva or Photoshop, which is ideal for long family lists and Hindi/Devanagari text.
- **Nothing gets left out.** Every name, date, venue, and R.S.V.P. credit is checked against your PDF or notes, and each weekday is verified against its date.

## Features

- **Consistent multi-slide invitation suites** in vertical 9:16 format for mobile screens, WhatsApp, and Instagram.
- **Master Block prompts:** one fixed style paragraph pasted word for word into every prompt, followed by a standard Scene / Text / Avoid structure that works in ChatGPT, Midjourney, Gemini, and other AI image generators.
- **Two text modes:** text inside the image for short slides, or background + Text Sheet for slides with family lists, addresses, or Sanskrit mantras.
- **Wedding typography hierarchy:** gold calligraphy for the couple's names, readable traditional serif for family credits, and bold serif for dates and venues.
- **Modular slide flow** that keeps residence, pre-wedding, and wedding venue addresses on their own uncluttered slides.
- **Verification Table** that shows every name, date, and address with its source, and flags anything missing.
- **Wedding video invite guidance:** subtle per-slide animation prompts for AI video tools and cross-dissolve stitching that keeps text sharp.
- **Support for multiple versions,** such as a full suite with Haldi and Mehendi plus a wedding-only cut.

## Supported Events and Cards

| Card | What it shows |
|---|---|
| Spiritual Opening | Lord Ganesha with a mantra and the couple's monogram |
| Family Invitation | Grandparents, the couple's names, and both sets of parents |
| Haldi, Mehendi, Sangeet | Event-specific attire, decor, and joyful family scenes |
| Ghudchadi and Baraat | Procession rituals with dancing crowds |
| Wedding Venue | Lawn or resort entrance with the complete address |
| Wedding Ceremony | The couple at the mandap with a quote, date, and time |
| Grand Finale | Couple portrait with R.S.V.P., Best Compliments, and Cute Invite credits |

## How It Works

1. **Share your details** in chat, or upload your printed wedding card PDF.
2. **The skill locks a visual style:** art style, ornate frame, monogram, and fonts.
3. **You choose a text mode** for each slide.
4. **You get one ready-to-paste prompt per slide,** plus Text Sheets for overlay slides.
5. **You review the Verification Table** and answer any open questions.
6. **Optionally, you get animation prompts** and stitching steps for a wedding video invitation.

## Example

See [`references/example-suite.md`](shaadi-card-creator/references/example-suite.md) for a complete fictional 6-slide suite with the Master Block, every prompt, Text Sheets, and a filled-in Verification Table. Each prompt follows this structure:

```
[MASTER BLOCK – identical on every slide]
SCENE: what the slide shows, and where the empty text area sits
TEXT:  exact lines to render (Mode A), or "leave empty for overlay" (Mode B)
AVOID: misspelled text, distorted faces, photorealism, cropped frame, ...
```

## Installation

### Claude Code

Copy the `shaadi-card-creator` folder into your personal skills directory:

```bash
git clone https://github.com/ashishsing112/shaadi-card-creator.git
cp -r shaadi-card-creator/shaadi-card-creator ~/.claude/skills/
```

Or place it in `.claude/skills/` inside a project to share it with that project.

### Claude.ai and the Claude App

Zip the `shaadi-card-creator` folder and upload it as a custom skill from Claude's skills settings.

### Other AI Agents

Add the `shaadi-card-creator` folder to the skills directory of any agent that supports the `SKILL.md` format.

## Usage

Once installed, just ask in plain language. The skill loads automatically:

- "Create a shaadi card for my brother's wedding. Here are the details..."
- "Turn this wedding invitation PDF into 9:16 slides for a WhatsApp video invite."
- "Make matching Haldi and Mehendi invitation prompts in royal miniature style."
- "Give me a wedding-only version and a full version with Haldi and Mehendi."

## Repository Structure

```
├── README.md
├── LICENSE
└── shaadi-card-creator/
    ├── SKILL.md              # Skill definition and step-by-step instructions
    └── references/
        └── example-suite.md  # Fully worked example suite
```

## FAQ

**Can AI create an Indian wedding invitation card?**
Yes. This skill writes the prompts and checks the details; you generate the images in any AI image generator, such as ChatGPT, Midjourney, or Gemini.

**How do I make a wedding video invitation for WhatsApp?**
Generate each 9:16 slide, animate it lightly in an AI video tool, then join the clips in a video editor with cross-dissolve transitions. The skill gives you the prompts and steps.

**Why does AI misspell names on wedding cards?**
Image generators struggle with exact text, especially Hindi and Sanskrit. Use Mode B: generate a clean background and overlay the text from the Text Sheet.

**Does it work with my printed invitation PDF?**
Yes. Upload the PDF and the skill extracts names, events, dates, and venues, then audits every slide against it.

**Can I use a different art style?**
Yes. The default is a royal Indian miniature oil-painting style, but you can ask for photorealistic, watercolor, flat vector, or any other look; it is then locked across all slides.

## License

Released under the [MIT License](LICENSE). Free to use, modify, and share.

## Keywords

Indian wedding invitation, shaadi card maker, digital wedding card, wedding e-invite, wedding video invitation, AI wedding card, Hindu wedding invitation, Haldi invitation, Mehendi invitation, Sangeet invitation, WhatsApp wedding invite, Instagram reel wedding invite, wedding card prompts, Claude skill, agent skill.
