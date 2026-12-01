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

### 4. Structure the Modular Slide Sequence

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

### 5. Write Self-Contained Prompts and Fact-Check

- **Self-Contained Prompts:** Repeat the full Art Style, Master Frame, and Typography instructions inside every single prompt so the user can copy-paste and generate each slide independently without losing consistency. Never leave placeholder shortcuts like "[Insert Master Frame here]" in final copy-paste prompts.
- **Strict Fact-Check:** Before delivering the final prompts, cross-check every slide against the user's PDF and chat notes. Verify exact name spellings, ensure both sets of parents are included, confirm R.S.V.P. vs. Best Compliments labels match the source, and check that every venue address is complete.

### 6. Provide Animation and Stitching Guidance (When Requested)

If the user plans to turn the slides into a video invite using AI video tools (such as Kling, Runway, or Luma):

- **Animate Individually:** Keep motion subtle (glowing light, floating petals, flickering fire, slight shimmer) so text stays sharp.
- **Avoid Cross-Slide Morphing:** Do not use two different text slides as Start and End reference frames, because AI morphing warps letters into unreadable artifacts. Instead, join individually animated clips in a video editor using Cross Dissolve or Dip to White transitions.
- **Finale Text-Fade Trick:** If the user wants text to disappear on the final couple portrait, generate two identical versions of the Finale slide (one with text, one clean without text) and use them as Start and End frames (or cross-dissolve them in an editor).
- **Text Cleanup Tip:** If an AI image generator misspells names or Devanagari script, suggest generating a clean background and overlaying the text in Canva or Photoshop using the recommended fonts.

## Gotchas

- **Mixing Art Styles:** Switching between photorealistic and illustrated slides breaks visual continuity when stitched into a video. Always state the locked art style explicitly in every prompt.
- **Wrong Protagonist:** Always verify whether the invite is from the groom's side or bride's side before describing solo pre-wedding scenes like Haldi or Mehendi.
- **Dropped PDF Details:** Users often upload a printed card PDF with subtle credits (bride's parents, R.S.V.P. list, children's "Cute Invite", or family business name). Always audit the final prompt list against the PDF so nothing is silently omitted.
- **Overcrowded Slides:** Cramming full venue addresses onto busy ceremony illustrations reduces readability. Use dedicated venue slides whenever multiple addresses or long landmarks are involved.
