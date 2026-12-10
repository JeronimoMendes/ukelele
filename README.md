# Cordas

A single-file web app for a virtual anniversary date. It starts as a close-up of strings over a sound hole and teaches you to play:

1. Pluck the strings
2. Learn their names (G · C · E · A, "My Dog Has Fleas")
3. Strum
4. First chord: Gm7
5. Am7 and B♭maj7
6. The intro of "Valsa" (Léo Middea), guided: Gm7 ×4 · Am7 · B♭maj7 · B♭maj7 · Am7 · B♭maj7 · Am7 · B♭maj7
7. The same intro with no help (this is the test)
8. **Reveal:** the camera pulls back to show the whole ukulele and a message

Ukulele voicings (G C E A frets): Gm7 0211 · Am7 0000 · B♭maj7 3210 · C9 3203 (free play only).

Everything (wood textures, string sound, reverb) is generated in the browser, so there are no assets or dependencies.
It's made for phones held upright (tested at iPhone 13 Pro size). On a desktop it renders as a phone-sized column.

## Personalise

Edit the `CONFIG` block near the top of the `<script>` in `index.html`: splash text, reveal title/message, and the tiny label inside the sound hole.

## Testing shortcuts

- `index.html?step=6`: jump to a lesson (1–8)
- `index.html?reveal`: jump straight to the reveal

## Sound on iPhone

The page asks iOS for "playback" audio, so it should play even with the silent switch on (iOS 17+). On older iOS, the silent switch mutes it.

## Hosting

It's one static file, so any static host works (GitHub Pages, Netlify Drop, etc.).
⚠️ A GitHub Pages URL for this repo would contain the word "ukelele", which gives away the surprise. Use a neutral repo or site name.
