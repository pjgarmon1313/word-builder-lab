# 🌼 Word Builder Lab

A groovy, bubbly, 70s-style word game for kids. Students snap **prefixes** and **suffixes** onto **root words**, match word parts to their meanings, and practise spelling with a clear read-aloud voice. It works for elementary classrooms and ESL learners.

It's a single HTML file with no install, no build step, no accounts and no tracking. Open `index.html` in a browser and play.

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

- `ROOTS`: root words and the words built from them, one per line, e.g. `un+kind=unkind|not kind; mean`. Add `h:1` to make a root Hard-only.
- `MATCH`: prefixes, suffixes and Latin/Greek roots for Match Up: `[type, part, meaning, example, level, meaning group]`.
- `PREFIX` / `SUFFIX`: the meanings shown in the Guide and the quizzes.

## Credits

- Fonts: [Fredoka](https://fonts.google.com/specimen/Fredoka), [Bagel Fat One](https://fonts.google.com/specimen/Bagel+Fat+One) and [Shrikhand](https://fonts.google.com/specimen/Shrikhand), from Google Fonts (SIL Open Font License).
- Everything else (art, sounds, confetti) is plain CSS, emoji and the Web Audio and Web Speech APIs.
