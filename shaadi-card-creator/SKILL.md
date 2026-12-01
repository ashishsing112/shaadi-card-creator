---
name: shaadi-card-creator
description: Create cohesive vertical 9:16 Indian wedding (shaadi) invitation suites, self-contained image-generation prompt sets, and video animation plans. Use when the user asks to design a shaadi card, Indian wedding invite, Haldi, Mehendi, Ghudchadi, Baraat, or wedding ceremony card, digital wedding video invite, or convert wedding details or an invitation PDF into a consistent multi-slide invitation.
---

# Shaadi Card Creator

Design consistent, multi-slide vertical (9:16) Indian wedding invitation suites and animation guides from user notes or an uploaded wedding card PDF. This skill ensures visual continuity across slides, accurate family and venue details, and readable typography so the cards can be shared individually or stitched into a video invite.

## When to Use

- The user wants to create a shaadi card, Indian wedding invitation, or pre-wedding invite (Haldi, Mehendi, Sangeet, Engagement, Ghudchadi, Baraat, Reception).
- The user uploads a wedding card PDF or shares raw event details and wants a vertical 9:16 digital invite or a series of image prompts.
- The user wants consistent prompts to stitch wedding slides into a video invite or reel.

## Steps

### 1. Gather and Verify Core Details

Extract all available facts from the user's message or uploaded PDF. If critical details are missing, ask briefly before drafting the full suite:

- **Side and Couple:** Confirm whether it is a bride's side or groom's side invite (so pre-wedding illustrations feature the right person), plus exact spellings and full vs. first-name preferences.
- **Family Credits:** Grandparents, both sets of parents, R.S.V.P. names, "With Best Compliments From" / "Sharing the Joy" names, "Cute Invitation From" (children), and any family business/establishment name.
- **Events and Schedule:** Exact dates, days, and times for each ceremony. Ask whether they need multiple cuts (for example, a Full Suite with Haldi/Mehendi and a Wedding-Only Suite).
- **Venues:** Separate full addresses for pre-wedding events, residence rituals (like Ghudchadi), and the main wedding venue (including specific lawn/hall names and landmarks).
- **Opening and Quotes:** Preferred spiritual opening (such as Lord Ganesha with a Sanskrit mantra) and any poetic verses.
- **Attire and Visuals:** Outfit colors/styles per event (for example, yellow kurta for Haldi, green kurta for Mehendi, sherwani and lehenga colors for the wedding) and preferred art style.

### 2. Lock a Master Aesthetic Protocol

To prevent jarring style jumps when slides are stitched into a video or PDF, define and lock one visual system before writing prompts:

- **Aspect Ratio:** Vertical 9:16 for mobile viewing and reels.
- **Art Style:** Pick one consistent style across all slides. Default to **Premium Digital Oil Painting / Royal Indian Miniature Style** (soft, dreamy, golden-hour lighting) unless the user asks for photorealism or flat vector art. Never mix photorealistic slides with cartoon or vector slides in the same suite.
- **Master Frame:** Define one ornate border motif repeated identically on every slide (for example, an antique 3D gold filigree frame with peacocks at the top corners, red roses at the bottom corners, and a cream silk texture background).
- **Monogram:** Define an intertwined initials gold foil monogram (styled like Didot, Bodoni, or Cinzel Decorative with a connecting swash).
- **Lighting and Crowd Context:** Match each scene's lighting and backdrop to its time and location (daytime floral residence for Haldi/Mehendi, twilight fairy-light residence for evening rituals, grand moonlit floral lawn for the wedding) and include joyful family crowds where culturally fitting.

### 3. Apply the Typography Hierarchy

Keep invitation text legible and formal while letting the couple's names stand out:

- **Couple's Names:** Large, stylized luxury gold calligraphy or flowing script.
- **Monogram:** Luxury intertwined serif (Didot, Bodoni, Cinzel Decorative).
- **Parents, Family Lists, Mantras, and Quotes:** Stylish yet clearly recognizable traditional serif (avoid overly ornate cursive that hurts readability).
- **Dates, Times, and Venues:** Clean, bold serif or block font for instant scanning.

### 4. Choose a Text Mode

AI image generators often misspell names, scramble long family lists, and break Devanagari script. Before writing prompts, offer the user two modes (they can be mixed per slide):

- **Mode A: Text in Image.** The prompt asks the generator to render the invitation text inside the artwork. Fastest, and works well for short text (couple's names, a single date line, an event title). Expect to regenerate slides with spelling errors.
- **Mode B: Background + Text Overlay.** The prompt generates the artwork with an intentionally empty, softly lit text area and explicitly no lettering. Deliver a separate **Text Sheet** for each slide that the user lays over the image in Canva, Photoshop, or a video editor.

Recommend Mode B for any slide with grandparents/parents lists, R.S.V.P. lists, full addresses, or Devanagari mantras, and whenever the card will be printed or shared widely. Mode A is fine for short-text slides when the user prefers speed.

A Text Sheet lists each line in reading order with its exact wording, font, relative size, color, and placement:

```
Slide 2 – Formal Host Invitation (Text Sheet)
Area: empty cream panel in the center, inside the master frame
1. "Smt. Kamla Devi & Late Shri Ramesh Chandra Mehta" | Cormorant Garamond SemiBold | small | deep maroon | top
2. "cordially invite you to the wedding of their grandson" | Cormorant Garamond Italic | small | maroon | below line 1
3. "Rohan" | Great Vibes | extra large | metallic gold | center
...
```

### 5. Structure the Modular Slide Sequence

Organize the suite into clean, focused slides so artwork and addresses do not crowd each other:

1. **Spiritual Opening:** Deity illustration (such as Lord Ganesha), mantra/invocation, and couple monogram.
2. **Formal Host Invitation:** Grandparents, stylized couple names, and both sets of parents.
3. **Pre-Wedding Venue (Optional):** Dedicated slide for residence/pre-wedding venue with daytime decor.
4. **Pre-Wedding Ceremonies:** Individual slides for Haldi, Mehendi, or Sangeet with event-specific attire and family crowds.
5. **Residence Ritual Venue (Optional):** Separate evening/twilight venue slide if a later ritual (like Ghudchadi) happens at the residence, keeping it distinct from daytime pre-wedding slides.
6. **Procession Rituals:** Individual slides for Ghudchadi and Departure of Baraat with energetic dancing crowds.
7. **Wedding Venue:** Dedicated slide for the main resort/lawn entrance with the complete address.
8. **Main Wedding Ceremony:** Couple at the Mandap near the holy fire with any poetic quote, date, and time.
9. **Grand Finale:** Full-body couple portrait in wedding attire with stylized couple names, R.S.V.P., Best Compliments, Cute Invite, and establishment details.

If the user requested multiple versions (such as with and without Haldi/Mehendi), provide the exact slide order for each version at the end.

### 6. Write Self-Contained Prompts

First write one **Master Block**: a single fixed paragraph that captures the locked aspect ratio, art style, master frame, monogram, color palette, and typography hierarchy. Show it to the user once, then paste it **word for word** at the start of every slide prompt. Never paraphrase or shorten it between slides; small wording changes are what cause style drift.

Build every slide prompt from the same four parts, in this order:

```
[MASTER BLOCK – identical on every slide]

SCENE: [what this slide shows: setting, time of day, lighting, characters,
attire, crowd, props, and where the empty text area sits]

TEXT: [Mode A: every line of text in quotes, top to bottom, with its font
style from the typography hierarchy]
  or
TEXT: [Mode B: "Leave the [area] empty and softly lit for text overlay.
Do not render any words, names, numbers, or symbols other than the
monogram."]

AVOID: blurry or misspelled text, extra fingers, distorted faces, modern
clothing, photorealistic elements, cropped frame, watermark.
```

- **Mode B Slides:** Keep the Master Block unchanged; the TEXT part tells the generator to leave the text area empty, and the slide's Text Sheet carries the typography instead.
- **Self-Contained Prompts:** Every prompt must work on its own when copy-pasted into an image generator. Never leave placeholder shortcuts like "[Insert Master Frame here]" or "same style as before" in final prompts.
- **Worked Example:** See [references/example-suite.md](references/example-suite.md) for a complete fictional suite: Master Block, full prompts, a Mode B Text Sheet, and a Verification Table.

### 7. Fact-Check and Deliver a Verification Table

Before delivering the final prompts, cross-check every slide against the user's PDF and chat notes, then show the result to the user as a **Verification Table** instead of checking silently:

| Item | Value Used in Slides | Source | Status |
|---|---|---|---|
| Groom's name | Rohan Mehta | PDF p.1 | ✅ Matches |
| Wedding date | Thursday, 18 February 2027 | Chat | ✅ Weekday verified |
| Haldi venue | (address) | PDF p.2 | ⚠️ PIN code missing in source |

The checks must cover:

- **Names:** Exact spellings of the couple, grandparents, both sets of parents, and every R.S.V.P. / Best Compliments / Cute Invite name. Keep honorifics (Shri, Smt., Late, Dr.) exactly as in the source.
- **Labels:** R.S.V.P. vs. Best Compliments vs. Sharing the Joy labels match the source.
- **Dates and Weekdays:** Confirm each weekday matches its date (run a quick calendar calculation with code if a tool is available; otherwise verify carefully). If the source's weekday and date disagree, flag it and ask; never silently pick one.
- **Times:** Consistent format (for example, "7:00 PM onwards") and plausible order across events on the same day.
- **Venues:** Every address is complete (venue/lawn name, street, landmark, city, PIN code where available).
- **Completeness:** Every event and credit in the source appears on some slide.

Mark anything missing or ambiguous with ⚠️ and list the open questions under the table.

### 8. Provide Animation and Stitching Guidance (When Requested)

If the user plans to turn the slides into a video invite using AI video tools (such as Kling, Runway, or Luma):

- **Animate Individually:** Keep motion subtle (glowing light, floating petals, flickering fire, slight shimmer) so text stays sharp.
- **Avoid Cross-Slide Morphing:** Do not use two different text slides as Start and End reference frames, because AI morphing warps letters into unreadable artifacts. Instead, join individually animated clips in a video editor using Cross Dissolve or Dip to White transitions.
- **Finale Text-Fade Trick:** If the user wants text to disappear on the final couple portrait, generate two identical versions of the Finale slide (one with text, one clean without text) and use them as Start and End frames (or cross-dissolve them in an editor).
- **Text Cleanup Tip:** If Mode A slides come back with misspelled names or broken Devanagari, switch those slides to Mode B and overlay the text from the Text Sheet. Animate Mode B backgrounds before adding the text layer so the letters never warp.

## Gotchas

- **Mixing Art Styles:** Switching between photorealistic and illustrated slides breaks visual continuity when stitched into a video. Always state the locked art style explicitly in every prompt.
- **Wrong Protagonist:** Always verify whether the invite is from the groom's side or bride's side before describing solo pre-wedding scenes like Haldi or Mehendi.
- **Dropped PDF Details:** Users often upload a printed card PDF with subtle credits (bride's parents, R.S.V.P. list, children's "Cute Invite", or family business name). Always audit the final prompt list against the PDF so nothing is silently omitted.
- **Overcrowded Slides:** Cramming full venue addresses onto busy ceremony illustrations reduces readability. Use dedicated venue slides whenever multiple addresses or long landmarks are involved.
- **Weekday Mismatches:** Printed cards and chat notes often pair a date with the wrong weekday. Always verify, and ask when the source disagrees with the calendar.
- **Midnight Muhurat:** Night weddings whose pheras run past midnight are often written as "the night of 18th/19th February". Keep the source's wording, and confirm which date the user wants shown.
- **Paraphrased Master Block:** Rewording the Master Block from slide to slide (even "gold frame" vs. "golden frame") causes visible style drift. Paste it verbatim.
