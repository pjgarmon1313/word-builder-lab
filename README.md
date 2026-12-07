# 🌼 Word Builder Lab

A groovy, bubbly, 70s-style word game for kids. Students snap **prefixes** and **suffixes** onto **root words**, match word parts to their meanings, and practise spelling with a clear read-aloud voice. It works for elementary classrooms and ESL learners.

It's a single HTML file with no install, no build step, no accounts and no tracking. Open `index.html` in a browser and play. It works on phones, tablets, Chromebooks and computers.

## 🇺🇸 English · 🇲🇽 Español

The start screen lets students choose a game:

- **English:** build English words (un- + kind + -ness = unkindness).
- **Español:** a full Spanish version that teaches Spanish prefixes, suffixes and roots (in- + feliz + -idad = infelicidad), with Spanish spelling tips (feliz → felicidad, rápido → rápidamente), ñ and accented letters in Spell It, and a Spanish read-aloud voice. Meanings appear in Spanish, and a **🇺🇸 Ver inglés** button shows the English meaning too.

Each language keeps its own stars and scores. Link straight to a version with `?lang=en` or `?lang=es`, and switch any time with the 🌐 button.

## Class code

The game opens on a **class code** screen (a number keypad). Once a device enters the right code it is remembered, so students only type it once. Five wrong tries pause the keypad for 30 seconds.

This is a light gate for a classroom, not real security: the page has no server, so the check runs in the browser. The code itself is never stored in the file, only a SHA-256 fingerprint (`GATE_HASH`). To change the code, generate a new fingerprint and replace `GATE_HASH` (and `GATE_LEN` if the length changes):

```
node -e 'console.log(require("crypto").createHash("sha256").update("wbl-gate-v1:" + "NEWCODE").digest("hex"))'
```

Changing the code locks every device again.

## Game modes

| Mode | What students do |
|---|---|
| 🔧 **Word Workshop** | Drag prefix and suffix tiles onto a root word to find every real word hiding in it. |
| 🏭 **Word Factory** | Word pieces float around. Grab them and drop them on the conveyor belt in the right order before time runs out. |
| 🧩 **Match Up** | Drag each prefix, suffix and Latin/Greek root onto its meaning. |
| ✏️ **Spell It!** | Look, cover, spell, check. Hear a word, spell it, and fix only the letters that are wrong. |
| 🎯 **Meaning Quiz** | A timed quiz on what words, prefixes and suffixes mean. |
| ✂️ **Word Splitter** | Cut long words into prefix, root and suffix. |
| 📖 **Guide** | Every prefix, suffix and root with its meaning and examples. |

## Levels

Every mode has three levels:

- 🌱 **Easy (Grades 2–3):** one prefix *or* one suffix, no tricky spelling changes.
- 🌿 **Medium (Grade 4):** words with up to three parts, plus some spelling changes (happy → happiness).
- 🌳 **Hard (Grade 5+):** longer words, extra roots and decoys, spelling traps, dictation and a faster clock.

Stars and best scores are saved in the browser (localStorage) on each device. Nothing is sent anywhere.

## Read-aloud voice (great for ESL)

Spell It! reads words aloud with the voice built into the device. It picks the clearest voice it can find, says each word twice, and can read a word **in parts** ("fear … less … ness … fearlessness") or read the meaning aloud too. Open **🗣️ Voice settings** to choose a voice and speed.

For the clearest voice, download a free high-quality one once:

- **Mac:** System Settings → Accessibility → Spoken Content → System voice → Manage Voices… → download a *Premium* or *Enhanced* voice (for example **Ava (Premium)**).
- **iPad / iPhone:** Settings → Accessibility → Spoken Content → Voices → English → download a *Premium* or *Enhanced* voice.
- **Chrome:** "Google US English" is very clear (it needs an internet connection).

## Playing it

- **On a computer:** download or clone this repo and open `index.html` in Chrome, Safari or Edge.
- **Online:** turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch) and share the link with students.
- Works with a mouse, a touchscreen or a keyboard (Enter builds and checks, and you can type letters in Spell It!).

## Changing the words

All word data sits near the top of the `<script>` in `index.html`:

- English: `ROOTS_EN` (one word per line, e.g. `un+kind=unkind|not kind; mean`), `PREFIX_EN`, `SUFFIX_EN` and `MATCH_EN`.
- Spanish: `ROOTS_ES` (e.g. `in+feliz=infeliz|que no es feliz; triste|unhappy`, with an optional spelling-tip code from `TIPS_ES`), `PREFIX_ES`, `SUFFIX_ES` and `MATCH_ES`.
- Add `h:1` to a root to make it Hard-only. All screen text for both languages is in `STR`.

## Credits

- Fonts: [Fredoka](https://fonts.google.com/specimen/Fredoka), [Bagel Fat One](https://fonts.google.com/specimen/Bagel+Fat+One) and [Shrikhand](https://fonts.google.com/specimen/Shrikhand), from Google Fonts (SIL Open Font License).
- Everything else (art, sounds, confetti) is plain CSS, emoji and the Web Audio and Web Speech APIs.
