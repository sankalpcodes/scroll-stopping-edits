# Scroll-stopping edits

**A moving dictionary of video editing styles and motion graphics templates.**

You know the look, but not what it is called. This site gives the proper name for 45 editing styles and templates, with a looping illustration of each one and steps that light up as the move happens.

![A phone frame showing an exploded view animation beside the title Scroll-stopping edit styles and motion templates](preview.png)

## What's inside

| Section | Styles | Examples |
|---|---|---|
| Cuts and edits | 11 | Match cut, speed ramp, whip pan, cold open |
| Camera and compositing | 9 | Dolly zoom, 2.5D parallax, bullet time |
| Motion graphics styles | 12 | Kinetic typography, mixed-media collage, exploded view |
| Motion graphics templates | 13 | Lower third, call-out, document highlight, map route |

Every entry has:

- its proper name, other names, and a tag if it is creator slang
- an animated illustration you can play, pause and scrub
- when to use it and where you may have seen it
- a short note on building it in [Remotion](https://www.remotion.dev)

There are also five ready-made combinations of hook, body and finish for common kinds of reel.

## How it works

It is one HTML file, with no framework, dependencies or video files. Every illustration is drawn in code on a canvas. It works on phones and desktop, supports arrow keys, and respects the reduced-motion setting.

Each style has its own link: add its id to the address, such as `#dolly` or `#match`.

## Run it locally

Open `index.html` in a browser. You need to be online for the fonts.

## Deploy to Netlify

Import the repository in Netlify and deploy. The settings are in `netlify.toml`, which also puts your site's address into the link preview tags.

## Add a style

Everything is in the script at the end of `index.html`:

1. `F` holds the drawings. Add a function that takes `t`, from 0 to 1, and draws one frame on a 180 × 320 canvas.
2. `ST` holds the steps. Each one has a start time and a short caption.
3. `A` holds the text: section, id, name, other names, creator-term flag, description, use, example and build note.

Use the same id in all three. Corrections to names and examples are welcome: please open an issue.

## Credits

- Typefaces: General Sans and Gambetta by [Indian Type Foundry](https://www.fontshare.com), loaded from Fontshare. Their licence does not allow sharing the font files in a repository, so please don't commit them here.
- The illustrations are original drawings, not stills from the films and shows named.
- Designed and built with Claude.
