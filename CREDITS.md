# Credits

Gone Diving is an original game. The lift maths, the start screen scene and the sound effects are made in code for
this game. No personal names here (G1.11).

## Music (found through the Patch.gg asset library)

- Start screen: "Autumn Day" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100765), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Changed by Patch: converted from MP3 to Ogg Vorbis, credit added to the Ogg comments.
  Changes for this game: the silent tail trimmed so it loops without a gap, level set to about -18 LUFS with its peaks under -1 dBTP (G5.28), saved as Ogg Vorbis. File `audio/title.ogg`.
- Gameplay: "Floating Cities" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1600018), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Changed by Patch: converted from MP3 to Ogg Vorbis, credit added to the Ogg comments.
  Changes for this game: the silent tail trimmed so it loops without a gap, level set to about -18 LUFS with its peaks under -1 dBTP (G5.28), saved as Ogg Vorbis. File `audio/play.ogg`.

## Font

- Title font: Saira Stencil One by The Saira Stencil Project Authors (https://github.com/Omnibus-Type/Saira), from the Google Fonts repository (https://github.com/google/fonts, `ofl/sairastencilone`). Licensed under the SIL Open Font License, Version 1.1 (`fonts/OFL-SairaStencilOne.txt`, https://openfontlicense.org).
  Changes for this game: saved as WOFF2 (`fonts/title.woff2`).

## Made for this game

- Pictures: the app icon (the diving bell), the brass helmet diver swimming and standing (`art/diver_swim.png`, `art/diver_stand.png`) and the far backdrop of the harbor moorings (`art/backdrop_moorings.png`, made again with no chains or buoys for the R1 fixes), made with Nano Banana (Google Gemini) through `tools/nano_banana.py` for this game from its own approved reference art. The diver's background was cut away in code. The one-colour icon for Android's themed icons is drawn in code. Our own.
- The start screen scene, Lowering the bell, drawn in code (`scripts/title_art.gd`). Our own.
- Sound effects: Brass and bubbles, made in code by `tools/make_sfx.py` (`audio/sfx/`). Our own.
- The menu sounds `audio/click.wav`, `audio/blip.wav` and `audio/pick.wav`, made in code by the explore starter. Our own.

## Tools

- Godot Engine 4.7. https://godotengine.org (MIT licence)
