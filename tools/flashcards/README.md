# flashcards
**by nitmoi** · necessity is the mother of invention

**Status:** v1 built. Tested in Chrome (headless, desktop and phone sizes), including card sounds and the library editor with Wikimedia responses mocked. Not yet tested in Firefox or Safari, and the live Commons lookup has not been run.
**Category:** Learning / kids
**Privacy:** settings, routines, library edits, saved pictures, sounds, voice clips, music and your own uploads stay in the browser. Network traffic: the picture and text lookup to Wikipedia when real photos is on (sends only the Wikipedia page name), the sound lookup to Wikimedia Commons when play sounds is on (sends only the sound search phrase), and the natural voice download from jsDelivr and Hugging Face, which asks first. Like any website visit, those services can see the visitor's IP address. The page has a Content-Security-Policy that only allows those hosts.

---

## What it does
- Setup screen: pick categories, shape a session, press start
- Fullscreen player: shows a picture, says what it is (gently), moves to the next card
- Pictures: hybrid. Wikipedia photos are downloaded once and cached in the browser (IndexedDB). Anything not cached falls back to an emoji, so it still works without internet once the page is open (the page itself is not cached for offline use).
- "save pictures for offline" button downloads everything for the selected categories in one go

## Session settings (all on the setup screen)
- Rounds (once / 2 / 3 / 5 / 10 / repeat until stopped), cards per round, shuffled or in order
- Mixed categories or one at a time
- Say each name 1x / 2x / 3x
- Time per card, rest between cards, "picture first" delay (guessing mode)
- How much to tell: name only / + fun fact / + more (first lines of the Wikipedia article)
- Words on screen on/off, voice, speed, pitch, volume, test button
- Night mode, fullscreen, sleep timer (finishes the current card, then says goodnight), photos on/off
- Routines: 3 built in (toddler gentle, bedtime wind-down, explorer 6-10) plus unlimited saved routines

## Natural voice (optional)
Voice type > "natural" uses Kokoro, an open neural voice model (Apache 2.0) that runs on the device, not a server.
- One-time download of the model (about 90 MB) from jsDelivr / Hugging Face the first time "test the voice" or "make voice pack" is used. The page asks before downloading and names both hosts.
- "make voice pack" turns each name and fun fact (and the "+ more" text if pictures were saved first) into a small audio clip stored in the browser (IndexedDB)
- After that, playback is instant and needs no internet once the page is open. The model is only needed again to make more clips.
- British voices: Emma, Isabella, Alice, Lily, George, Fable, Lewis, Daniel. Also two American voices.
- Clips are made at a gentle base speed; the speed slider then adjusts playback. Pitch only applies to the browser voice.
- Anything without a clip falls back to the browser voice.
- Generation runs on the CPU (WASM), so expect a few minutes per category. If opened from a file and it errors, use the GitHub Pages link.

## Background music (optional)
Tickbox in the comfort settings. A soft music-box synth plays quietly under the cards and dips while the voice speaks. It pauses with the session and fades out at the end.
- Tunes (all old public-domain nursery tunes, written in the page as notes): Twinkle Twinkle, Row Row Row Your Boat, Frere Jacques, Mary Had a Little Lamb, London Bridge, or all shuffled
- Also a "gentle original music box" that makes up slow pentatonic notes as it goes
- Preview button, separate music volume and music tempo (0.5x to 1.25x, pitch preserved for your own files; also speeds or slows the music-box tunes)
- No audio files are used. Everything is synthesised in the browser, so it works offline.
- "Wheels on the Bus" is deliberately not included: its published version (Verna Hills, 1939) may still be in copyright.
- **My own music:** "add files" stores mp3 / ogg / wav files in the browser (IndexedDB). They appear in the tune dropdown as "my music: name" or "all my music, shuffled", play under the cards, dip under the voice and work offline. Remove them with the x on each chip. "delete voice packs" does not touch them.
- Classical pieces (Hungarian Dance No. 5, Rondo alla Turca, Canon in D): the compositions are public domain, but a recording or arrangement can have its own copyright or licence. Use recordings marked public domain / CC0, or CC-BY with credit given, and check the licence on each download page. If this is ever sold in a bundle, stick to CC0 / public domain recordings only.
- Add a tune: add one line to `TUNES` in the page. Format: letter, optional ^ (octave up) or _ (octave down), optional :beats. Example `C D E:2`.

## Sounds for cards (optional)
Tickbox "play sounds" in the what-is-said settings. Only cards that have a sound line get one, so a tree stays silent. The switch says on the page that sounds are looked up on Wikimedia Commons (commons.wikimedia.org) and downloaded from upload.wikimedia.org, and that only the search phrase is sent.
- The sound lines live in one `SOUNDS` list in the page. Key is the category id and card name, value is a search phrase. Example: `'animals:Cow':'cow moo'`.
- The first time a card with a sound line plays (or when "save pictures and sounds for offline" is pressed), the page searches Wikimedia Commons for an audio file, picks a short one, and keeps it in the browser (IndexedDB, key `sfx|category:name`). After that it plays with no internet once the page is open. Only files served from upload.wikimedia.org are used. A search that finds nothing is remembered too, so it is not retried every time.
- Played after the name, before the fun fact, at most 8 seconds. Music dips while it plays.
- A small credit line (file name, author, licence) shows in the bottom corner while the sound plays. Keep it, some Commons licences need credit.
- Sounds are kept by "delete voice packs" and removed by "clear saved pictures".
- If a card gets the wrong sound, change its search phrase in `SOUNDS`, then clear saved pictures so it looks again.
- Recordings of people saying a word (file names like `En-us-bagpipes.ogg` or `LL-Q1860 (eng)-...`) are skipped, and a file is only used if its name mentions a word from the search phrase (words like call, sound or music do not count). So a card with no good match stays silent instead of playing the wrong thing. A Latin name often finds better recordings, for example `vulpes vulpes` for the fox.
- Sounds saved by the older search are looked up again once, when the card next plays with sounds on.
- Quality depends on what Commons has for the phrase. Animals and sirens should be fine. Instruments and tools are more hit and miss.

## Library (edit everything)
The last card on the setup page, "library". Open a category, then a card.
- Edit per card: name, emoji, fun fact, "more" text, Wikipedia page (text and pictures), picture-only page (for flags), sound search phrase.
- Pictures: see the current one, upload your own (JPEG, PNG, WebP or GIF, up to 20 MB; large images are shrunk to 1400 px), remove yours, or search Wikipedia again.
- Sounds: play, upload your own mp3/ogg/wav (up to 10 MB), remove yours, or search Commons again. A card with your own sound plays it even with no search phrase.
- Add cards to any category, add whole categories, hide built-in cards or categories (and bring them back), reset a card to built-in, search across all cards.
- Export my edits / import edits saves the text side as a JSON file. Uploaded pictures and sounds are not in the file, they stay in the browser. An imported file is checked field by field first; a file with the wrong shape is rejected and nothing is changed. Stored edits are checked the same way when the page opens.
- How it is stored: built-in data is never changed. Your changes are kept as a list of differences in localStorage (`fc_user`) and laid over the built-in cards. Reset all edits clears that list.
- Each card keeps a stable id (category plus its original name), so renaming a card does not lose its saved picture or sound. Voice clips for the natural voice are keyed by the spoken text, so changed text needs "make voice pack" again.
- Your uploaded pictures are stored under `u|id` in the picture store and survive "clear saved pictures". Your sounds are stored under `usfx|id`.

## Controls while playing
space = pause/play, left/right = back/next, esc = exit, f = toggle fullscreen. In full screen the browser uses the first esc to leave full screen (the session pauses); press esc again to exit.

## Categories (~235 cards)
animals, uk animals, uk trees and plants, birds, sea creatures, dinosaurs, countries (flags), vehicles, instruments, fruit, vegetables, planets and space, tools

## Adding a category
Open `flashcards.html`, find `CATEGORIES`, add one object:
```js
{id:'insects',name:'insects',e:'🐝',items:[
  I('Bee','🐝',"Bees make honey and help flowers grow."),
  I('Ladybird','🐞',"A ladybird is red with black spots.",'Coccinellidae'),
]}
```
`I(name, emoji, fact, wikipediaTitle?, imageTitle?)`. Wikipedia title is only needed when the page name differs from the card name.

## Notes
- Opened from a file (file://), the picture cache belongs to that file location. Moving the file means re-downloading. Hosted on GitHub Pages the cache is stable.
- Voices come from the device. Default is the first en-GB voice, otherwise any English voice. Changeable on the setup screen.
- Pictures are from Wikipedia / Wikimedia Commons under various open licences. They are fetched at runtime and not redistributed in the file. Worth remembering if this is ever sold as part of a bundle.

## TODO
- [ ] Test in Firefox: speech, fullscreen, offline mode (DevTools > Network > offline)
- [ ] Test natural voice in Firefox (model load, clip generation time, playback)
- [ ] Option to use WebGPU for faster generation if available
- [ ] Record-your-own-voice clips (shares the same clip store)
- [ ] Test background music in Firefox (volume balance against the voice, my own music files)
- [ ] Test card sounds in Firefox: which phrases pick a good file, how long the first lookup takes, credit line placement
- [ ] Spoken fallback for cards with no sound found (say "Moo" with the voice)
- [ ] Test the library editor in Firefox: edit a name, upload a picture and a sound, add a card, export then import
- [ ] Include uploaded pictures and sounds in the export file (optional, files get large)
- [ ] Non-English words with a matching voice language
