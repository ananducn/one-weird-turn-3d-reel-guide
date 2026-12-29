# Make a 3D story reel with Claude

A step-by-step guide to the **Ice Orchard** reel from [@oneweirdturn](https://www.instagram.com/oneweirdturn/): paper people in a 3D world, a 60-second story, and one real fact at the end.

Everything on screen is drawn by code. No Blender, no After Effects, no video AI. The voice comes from a text-to-speech tool, or you can record your own.

## What you need

- **Claude Code**, or another coding agent that can write files and run commands on your computer
- **Google Chrome**, which draws the 3D frames
- **Node.js** and **ffmpeg** (both free)
- **A voice:** your own recording, or a text-to-speech tool such as ElevenLabs
- A computer with a reasonably good graphics chip. Our 62-second reel took about 13 minutes to render on an Apple M1

## The idea behind the format

Someone does something that looks stupid. Everyone laughs. Then it turns out to be brilliant.

| Time | Beat | In Ice Orchard |
|---|---|---|
| 0–5 s | A strange act, in one sentence | He sprays his orchard with water so it won't freeze |
| 5–10 s | Why it matters | No blossoms, no apples all year |
| 10–13 s | A rival laughs | "Growing ice cubes, old man?" |
| 13–18 s | A contest | The juice factory picks one farm at sunrise |
| 18–33 s | The rival seems to be winning | His trees look perfect, then he panics |
| 33–37 s | The rival fails | He stops the water too early |
| 37–41 s | An everyday comparison | Stepping out of the shower into a cold breeze |
| 41–50 s | How it really works | Water gives off heat as it turns to ice |
| 50–57 s | The odd choice wins | Every flower is still alive |
| Last 5 s | The joke comes back | "Ice cube?" |

**A good topic passes this test:** it looks wrong at first, it has a real reason you can check, the failure can be *seen*, and someone would naturally laugh at it.

## Step 1: Write the story

```text
Write a 60-second story reel script about this real fact:
[YOUR FACT, WITH A SOURCE LINK]

Structure:
1. Hook: one sentence with a contradiction, finished within 5 seconds. Someone
   does something that looks stupid, on purpose. No greeting, no topic name.
2. Why it matters.
3. A rival laughs with one short, quotable line.
4. A contest with a deadline.
5. The rival seems to be winning, then fails in a way we can see.
6. A one-line comparison from everyday life, starting with "Ever...".
7. The real explanation, in plain words.
8. The strange choice wins.
9. The last line turns the rival's joke around.

About 200 to 220 words. Short, everyday words. Mix long sentences with very
short ones. Tell me which parts are true and which are invented. Check the fact
against the source before you write.
```

## Step 2: Make the voice

Record it yourself, or paste the script into a text-to-speech tool and choose an energetic storyteller voice. Save it as `voice.mp3` in your project folder.

Always make the voice **before** the animation. The pictures follow the voice, not the other way round.

```text
Here is my recording: voice.mp3, and the script: script.txt.

1. Shorten the long pauses, but keep a small breath before each surprise. Don't
   cut off the ends of words.
2. Speed it up slightly if it feels slow, without changing the pitch.
3. Find the start and end time of every word and save them in a file. Every
   shot, caption and sound must use these times.
```

## Step 3: Build the world

```text
Build a vertical 1080x1920, 30 fps animated film with WebGL2 in plain
JavaScript, drawn frame by frame in headless Chrome.

STYLE
- Detailed 3D world: real light and shadows, fog, reflections, soft lens blur.
- Flat 2D people standing in it like paper stickers: a thick white cut edge,
  simple shapes, big expressive eyes, small paper thickness and real shadows.
- Give the hero and the rival different colours, and use those colours for
  their things too.
- One small animal in the background that reacts to the story.

QUALITY
- Draw every frame as the average of 24 to 32 pictures. Move the camera, light
  and lens a tiny bit each time. This gives motion blur, soft shadows and smooth
  edges.
- For ice and glass, skip pixels at random in each picture, so the average looks
  see-through.

WORLD FOR THIS STORY
[DESCRIBE YOUR PLACE, OBJECTS, WEATHER AND TIME OF DAY]

Draw original characters. Don't copy an existing page, film or brand.
Show me a few still frames before you animate anything.
```

## Step 4: Direct the camera

```text
Make a shot list from the word times, then animate it.

- The camera never stands completely still. Each move must end on something new.
- Hook: start close on the person, then pull back to show the whole place.
- Use a hard cut to change time, place or idea. Use a fast blurred sweep to
  compare two people in the same place.
- Push in on the small detail that matters.
- Explain inside the scene, with see-through objects, arrows or a gauge. No
  separate slides.
- Change the light with the story: dusk, night, cold dawn, golden win.
- Something new at least every 3 to 5 seconds.

Captions: one or two words at a time, white with a thick dark outline, about 70%
down the screen, matched to the voice. Never cover a face or an important object.
```

## Step 5: Add music and sound

```text
Create the music and sound effects in code. Don't use samples.

- Playful plucked notes for the joke, a cold pad for the wait, faster notes for
  the panic, warm chords for the win.
- Match effects to the action: water, wind, cracks, clinks, whooshes on cuts.
- Leave near silence after the biggest mistake.
- Lower the music while the voice is speaking.
- Finish at about -14 LUFS, with peaks below -1 dB.
```

## Step 6: Check it, then render

Ask for a cheap preview first. It saves a lot of time.

```text
Before the full render:
1. Draw one small frame for every 0.4 seconds and put them on one sheet. Look at
   it and list every problem: cropped faces, covered text, too bright, too empty,
   unclear story.
2. Run speech recognition on the finished sound mix and compare it with the
   script. Fix words that are cut off or hidden by the music.
3. Fix everything, show me the new sheet, and wait for my OK.

Then render at full quality and put the frames and sound into an MP4.
```

## Common problems

| Problem | Say this |
|---|---|
| Everything looks washed out | "Lower the exposure and the glow. Keep the night dark and the characters bright." |
| Two people don't fit in the frame | "This is a tall, narrow frame. Move the camera back and bring them closer together." |
| Stars or lights appear in small clusters | "Don't apply the lens blur to the sky." |
| Ice looks like soap bubbles | "Make the ice pieces smaller, denser and bluer, and add long icicles." |
| The last words are cut off | "You trimmed the pauses too tightly. Keep the full ending of each phrase." |
| The story isn't clear without sound | "Show the strange act and the failure with one big, bright object." |

## Before you post

- Check the fact once more, and don't present invented characters as real people.
- If you use an AI voice, turn on Instagram's AI label.
- Use your own characters, story and name. That is what people will remember.

## Try one of these

- A tower was falling over, so they dug soil out from under it.
- A builder left a gap in every rail of a brand-new railway.
- A wildfire was coming, so he lit another one.

Look up the real reason first, then start at Step 1.

---

Made for the One Weird Turn reel. The fact behind Ice Orchard: [FAO guide to frost protection, chapter 7](https://www.fao.org/4/y7223e/y7223e0d.htm).
