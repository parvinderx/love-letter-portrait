# 🤍 Love letter portrait

*A portrait written only with "I love you", in 50 languages.*

Thousands of tiny words — "I love you", "मैं तुमसे प्यार करता हूँ", "Je t'aime", "사랑해", "愛してる" and more —
are lit letter by letter by the photo underneath, until the words become her face.

**Live page:** https://parvinderx.github.io/love-letter-portrait/

## Try it
- **Tap here** to start: the song (`song.mp3`) fades in, and the words drift into place one by one, writing the portrait slowly from top to bottom (about 25 seconds). The glow pulses with the beat of the song.
- The **♪** button (bottom left) turns the sound on and off; **↺** writes the portrait again.
- **Move the mouse** (or drag a finger on a phone) over the portrait: the words under it take the photo's real colour and float.
- The word you are on lights up and floats above in pink, with its language — e.g. *Jag älskar dig · Swedish · I love you* — and little hearts rise from it.
- It fits any screen, and the page does not scroll.

## Run it on your computer
You need **Node.js** (https://nodejs.org).

```bash
npm start
```

Then open **http://localhost:5173**. (Opening `index.html` directly from the folder will not work: the browser blocks reading the photo's pixels from a file.)

## Change it
All the settings are at the top of the script in `index.html`:
- `LOVE` — the phrases and their languages (add a line to add a language)
- `FONT_PX`, `LINE`, `FACE` — text size and the finer, brighter text on the face
- `HOVER`, `HOVER_BRIGHT`, `HOVER_SAT` — size, brightness and richness of the colour under the mouse
- `PHOTO`, `FIT_MARGIN` — where the photo sits and how much it fills the screen
- `INTRO` — the opening: `spread` (how long the writing takes), `fly` (how long each word takes to settle), `drift`, `grain`
- `SONG`, `SONG_VOLUME` — the song file next to `index.html` (now `'song.mp3'`); set `SONG = ''` for the soft music box made in code (it is also used if the file is missing)
- `DEFAULT_PHOTO` — the picture (a photo with a transparent background works best)

## Credit
Built on the "Love letter portrait" starter code by **[@arpita_techai](https://instagram.com/arpita_techai)** (github.com/Argupta99/creative-code-reels).
