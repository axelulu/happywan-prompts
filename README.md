# HappyWan prompts

Sixteen copy-ready prompts for Alibaba's HappyWan video model, written for long multi-shot takes, dialogue and sound, plus templates for 45-second takes, references and timed edits.

> Maintained by the team behind [HapyWan](https://hapywan.org/), an independent web app that runs the model. We are not affiliated with, endorsed by or sponsored by Alibaba. The prompts work anywhere you can run HappyWan.

HappyWan is Alibaba's all-in-one AI video model, released on December 8, 2026. It makes clips of up to 45 seconds at 480P, 720P or 1080P from text, first and last frames or references, generates the sound with the picture, and extends and edits video. So every prompt here plans the soundtrack and the shots as well as the scene.

## Contents

- [Anatomy of a HappyWan prompt](#anatomy-of-a-happywan-prompt)
- [The prompt library](#the-prompt-library)
- [45-second takes](#45-second-takes)
- [Reference prompts: Image 1, Video 1, Audio 1](#reference-prompts-image-1-video-1-audio-1)
- [Timestamp edits and extensions](#timestamp-edits-and-extensions)
- [Where to run them](#where-to-run-them)
- [Use and license](#use-and-license)

## Anatomy of a HappyWan prompt

Write the scene first, then the sound, then the timeline.

- **Subject and action:** who is on screen and what they do
- **Setting and light:** place, weather, time of day
- **Camera:** one move per shot, such as dolly-in, orbit, tracking or static
- **Sound:** the spoken line in quotes and its language, then effects, ambience and music
- **Shots for long takes:** “Shot 1 (0–5 s)…, Shot 2 (5–10 s)…”

Match the length to the prompt: 5 or 10 seconds for one shot, 15 or 30 for several. Change one thing at a time (the subject, the place or the sound) and keep the structure, so you can see what changed.

## The prompt library

Each prompt uses text or one starting image and lasts at most 30 seconds.

### Multi-shot takes (15–30 seconds)

**Diner at 2 a.m.**

```text
Shot 1 (0–5 s): rain on a diner window at night, neon outside. Shot 2 (5–10 s): a woman in a yellow raincoat sits at the counter and says “I quit today.” Shot 3 (10–15 s): her friend laughs and says “Finally.” Shot 4 (15–20 s): close-up of two coffee cups clinking. Warm light, rain and a soft jukebox.
```

**Lighthouse storm**

```text
Shot 1 (0–5 s): wide shot of storm waves hitting the rocks below a lighthouse. Shot 2 (5–10 s): the camera pushes toward the lit window. Shot 3 (10–15 s): inside, a keeper writes in a logbook by lamplight. Thunder, wind, a scratching pen.
```

**Kitchen short film**

```text
Shot 1 (0–6 s): a grandmother kneads dough, flour in the air. Shot 2 (6–12 s): a child says “Can I help?” and she laughs. Shot 3 (12–18 s): both press cookie cutters. Shot 4 (18–24 s): the oven door opens to golden cookies. Shot 5 (24–30 s): they eat one at the window. Soft piano, warm light.
```

**Night market chase**

```text
Shot 1 (0–5 s): a teenager grabs a dumpling and runs through a crowded night market. Shot 2 (5–10 s): the vendor shouts “Hey, you forgot to pay!” Shot 3 (10–15 s): tracking shot weaving past lanterns and steam. Shot 4 (15–20 s): he stops, turns back and pays, both laugh. Sizzling grills, scooter horns.
```

### Dialogue and audio cues

**Weather report**

```text
A TV weather presenter in a blue suit points at a storm map and says in English “Bring an umbrella tomorrow.” Studio lighting, medium shot, a soft music bed.
```

**Bilingual greeting**

```text
A hotel receptionist smiles at the camera and says in Spanish “Bienvenidos”, then in English “Welcome, your room is ready.” Lobby ambience, a bell rings once, medium close-up.
```

**Street violinist**

```text
A street musician plays violin in light rain at night, neon reflections on wet stone. Only the violin, footsteps and rain are audible, no other music. Slow dolly-in.
```

**Quiet snow**

```text
Two sled dogs pant as they pull a sled across fresh snow at dawn. Only the crunch of snow, the panting and the wind, no music. Low tracking shot.
```

### Image to video (one starting frame)

**Portrait comes alive**

```text
Starting from the uploaded portrait: she blinks, turns her head toward the window and smiles, a breeze moves her hair, slow push-in, quiet room tone.
```

**Product turntable**

```text
Starting from the uploaded product photo: the camera orbits slowly around it, a soft rim light sweeps across, a subtle electronic hum.
```

**Landscape timelapse**

```text
Starting from the uploaded landscape photo: clouds race across the sky, light shifts from noon to golden hour, grass moves in the wind, distant birds.
```

**Sketch to scene**

```text
Starting from the uploaded pencil sketch of a street: color fills in, people start walking, a tram passes, city sounds rise, slow pull-back.
```

### Ads, explainers and vertical

**Water bottle ad**

```text
Shot 1 (0–5 s): ice cubes drop into a matte black bottle in slow motion. Shot 2 (5–10 s): a hiker drinks from it on a summit. Shot 3 (10–15 s): the founder says “It keeps ice for two days.” Upbeat acoustic music.
```

**How a bike gear works**

```text
A close-up explainer of a bicycle gear shifting: the chain moves to a larger cog, labelled only with arrows, a calm narrator says “Bigger cog, easier climb.” Clean white studio, slow orbit.
```

**Matcha pour (9:16)**

```text
Vertical close-up of hands whisking matcha and pouring it over ice, soft morning light, the whisk and the ice audible.
```

**Dog catch (9:16)**

```text
Vertical slow-motion shot of a golden retriever leaping to catch a ball on a beach, waves and a happy bark.
```

## 45-second takes

To use HappyWan's full 45 seconds, extend a 30-second prompt from the library with three more shots and keep each character's description identical in every shot. Alibaba's launch material, as reported by [IT Home](https://www.ithome.com/1/038/316.htm) (in Chinese), says spatial consistency across shot cuts still has room to improve, so restate the place when the camera cuts. For example, after “Diner at 2 a.m.”:

```text
Shot 7 (30–35 s): the same woman in the yellow raincoat walks out of the diner into the rain. Shot 8 (35–40 s): wide shot of the empty street, neon signs flickering, a bus passing. Shot 9 (40–45 s): she looks back at the window and smiles; the music swells, then rain only.
```

## Reference prompts: Image 1, Video 1, Audio 1

In the API, references are numbered by type in the order you send them, and the prompt refers to them as Image 1, Video 1 or Audio 1 ([HappyWan API reference](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)). Give each reference one job: a face, a product, a motion or a voice.

```text
Image 1 is the main character and Image 2 her red bicycle; she rides it along a seaside road at sunset, tracking shot, waves and a bell ring
```

```text
Use the camera movement of Video 1 and the product from Image 1: a slow orbit around the bottle on a marble counter, soft studio light
```

```text
The man in Image 1 speaks the line in Audio 1 to the camera in a quiet office, medium close-up, lips in sync
```

## Timestamp edits and extensions

HappyWan can change one thing inside a time range of an existing video. In [ifanr's review](https://www.ifanr.com/1699339) (in Chinese), swapping a glass cup for a white ceramic mug left everything outside the edited window unchanged. Name the time range, the change and what must stay the same.

```text
In Video 1, from 0:12 to 0:16, replace the glass cup with a white ceramic mug; keep everything else unchanged
```

```text
Extend Video 1 by 10 seconds: the dog runs off the beach toward the camera, same light, same waves
```

## Where to run them

- In Alibaba's own app at [happywan.cn](https://www.happywan.cn/), in English [happywan.com](https://www.happywan.com/), and in the Qwen app.
- Through the API on [Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/happywan).
- On [HapyWan](https://hapywan.org/), in the browser: a new account gets one free 2-second 480p HappyWan video, once per network every 30 days; more videos need credits. Its [prompt page](https://hapywan.org/happywan-prompts) has this library with a box to paste a prompt into.

## Use and license

Use the prompts for anything, including commercial work; a video you make from them needs no credit. Run them within the rules of the app or API you use.

The text of this collection is licensed under [CC BY 4.0](LICENSE). If you republish the collection itself, credit HapyWan with a link to https://hapywan.org/.

[`prompts.json`](prompts.json) has the same prompts and groups for scripts.

Last updated: December 20, 2026.
