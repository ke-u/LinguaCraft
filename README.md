<div align="center">

<img src="screenshots/logo.png" alt="LinguaCraft" width="150">

# LinguaCraft

### Learn a language by playing Minecraft.

[![Latest release](https://img.shields.io/github/v/release/ke-u/linguacraft?label=latest&style=flat-square&color=6a5acd)](https://github.com/ke-u/linguacraft/releases/latest)
![Minecraft](https://img.shields.io/badge/minecraft-1.20.1%20%7C%201.21.1%20%7C%2026.3-62b47a?style=flat-square)
![Loader](https://img.shields.io/badge/loader-fabric-dbb69b?style=flat-square)
![Languages](https://img.shields.io/badge/languages-23-b0a8ff?style=flat-square)
[![Ko-fi](https://img.shields.io/badge/support-ko--fi-ff5e5b?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/linguacraft)

**[Download](https://github.com/ke-u/linguacraft/releases/latest)** &nbsp;·&nbsp;
**[Installation](#installation)** &nbsp;·&nbsp;
**[FAQ](#faq)** &nbsp;·&nbsp;
**[Report a bug](https://github.com/ke-u/linguacraft/issues)**

<img src="screenshots/prompt.png" alt="A LinguaCraft prompt" width="640">

</div>

---

## About

Ever wanted to learn Japanese, German or Spanish, but flashcards put you to sleep? **LinguaCraft** turns
the game you already play into your study session.

Every time you pick something up, the mod asks you what it's called in the language you're learning.
Say it out loud into your microphone (or type it) and the item is yours. Get it wrong and it's gone,
unless you'd rather it stayed on the ground for another try. Start with a big hint, and as you get better the hints fade away until you know the word by
heart.

It's all done on your own computer. No account, no subscription, and your voice never leaves your PC.

---

## Features

**Say it to keep it**
Pick up an item and a prompt asks for its name. Answer by voice or by typing. Each word climbs the same levels in every language, New → Beginner → Intermediate → Advanced → Master, from a full hint to no hint at all, and its name in your inventory slowly turns into the language as it goes. Japanese also shows the script you're on: Romaji, Kana, Kanji.

<div align="center">
<img src="screenshots/stage.png" alt="A word's level in a prompt" width="560">
</div>

**Type it instead**
No mic, or somewhere you can't talk? Type the answer. It works in the language's own script or in Latin letters: `木`, `き` or `ki`; `дерево` or `derevo`.

<div align="center">
<img src="screenshots/typing.png" alt="Typing an answer" width="560">
</div>

**Kanji and their readings**
Learning Japanese? Words start in kana with romaji to help you read them, then the kanji take over. Each word's kanji are shown in pink with the kana reading underneath, in prompts and on the word hunt tracker, so you learn how it's written as well as how it sounds.

<div align="center">
<img src="screenshots/prompt1.png" alt="Kanji with the kana reading underneath" width="560">
</div>

**Pick and test your microphone**
Choose which mic LinguaCraft listens to in *Settings → Speech → Microphone*. A live level bar shows when you're being heard, **Hear yourself** plays your mic back to you in real time, and **Mic boost** turns up a quiet mic. Nothing is recorded or saved.

<div align="center">
<img src="screenshots/mic.png" alt="Microphone settings" width="560">
</div>

**Real pronunciation**
Install the optional **[LinguaCraft Voices](https://github.com/ke-u/linguacraft-voices)** add-on and every block, item, mob and potion effect is spoken by a natural voice. **Hear it** replays the word during any prompt (3 times by default; 1, 3, 5, 10 or unlimited), and you can hear any word again by clicking it in your Discoveries. Set how loud words are with *Voice volume*. Speech models and voices are only downloaded after you say yes.

<div align="center">
<img src="screenshots/download.png" alt="Choosing what to download" width="560">
</div>

**Prompts at your pace**
Set a prompt cooldown (1 to 30 minutes) in *Settings → Timing* and you're asked now and then through a session instead of about everything you mine. Pickups in between go straight into your inventory, and new words land in your Discoveries untested (0 right, 0 wrong) until a prompt asks you. Crafting has its own separate cooldown.

<div align="center">
<img src="screenshots/cooldown.png" alt="Prompt and crafting cooldowns" width="560">
</div>

**Play on servers**
LinguaCraft works in multiplayer too. Prompts become a small card at the side of the screen, so the game keeps going while you answer out loud (press **R** to hear the word again, **Y** to type, your drop key to skip). On servers running the **[LinguaCraft Server](https://github.com/ke-u/linguacraft-server)** add-on, items wait in the air for your answer, just like in singleplayer, and other LinguaCraft players who reach a floating item can race you for it: first to say it right gets it. Walk away from it and its prompt closes, leaving it for someone else. On any other server, pickups are practice and nothing is taken, unless you switch on *Drop on a miss*.

<div align="center">
<img src="screenshots/side-card.png" alt="The prompt card at the side of the screen, with a word hunt at the top" width="560">
</div>

**Matches with friends**
On a server running LinguaCraft Server, host a word hunt match from *Word hunts → Host match* (or `/linguacraft compete <players>`). **Compete**: everyone gets the same word, and the first to pick that item up and say it right scores. **Co-op**: find them together. Each round picks one of the languages you chose, and the host sets the rest: rounds, time per word (or no limit), easy or hard words, how the word is shown, signal bars, a point off for wrong answers, hints that unlock over time, and what happens on a wrong count.

<div align="center">
<img src="screenshots/match-setup.png" alt="Setting up a match" width="560">
</div>

Invited players get a pop-up with the match's rules, and every invite and result is kept under **Matches**. Anyone missing a speech model for the match's languages is offered the download.

<div align="center">
<img src="screenshots/match-invite.png" alt="A match invite" width="560">
</div>

<div align="center">
<img src="screenshots/matches.png" alt="Invites and past matches" width="560">
</div>

**Shared word hunts**
On a server with LinguaCraft Server, everyone hunts the same word together, each in the language they're learning, and can vote to skip it. Prefer your own? Turn on *Solo word hunts*.

**Bedtime quiz**
Lie down in a bed and a quick mix-and-match quiz comes up on the words you met that day: match each word to its item (or sound). On a server, the night is skipped once everyone has been to bed and done their quiz, or by a vote.

<div align="center">
<img src="screenshots/bedtime-quiz.png" alt="The bedtime quiz" width="560">
</div>

**Counting**
Pick up several of something and you're asked for the whole amount the way the language says it: 五块沙子, 丸石三個, two stacks of apples, два железных меча. Crafting is counted too, and word hunts can ask you to find several of an item. Big amounts are split so every number is exact (92 cobblestone: one stack, then twenty-eight). Install **[LinguaCraft Counting](https://github.com/ke-u/linguacraft-counting)** to hear the numbers spoken, and tune it all in *Settings → Counting*.

<div align="center">
<img src="screenshots/counting-settings.png" alt="Counting settings" width="560">
</div>

**Mob names**
Hit a monster to hear its name, or right-click an animal, villager or iron golem. You never have to hit the cow.

**Word hunts**
Every so often you're given a word to go and find. You hear it, but you don't see what it means. The word plays louder and faster the closer you get, and hint icons tell you whether to mine it, chop it, farm it or fight for it. Things you can only craft become side quests.

<div align="center">
<img src="screenshots/word-hunt.png" alt="Word hunt" width="560">
</div>

**Discoveries**
Press **J** for a record of every word you've found: how well you know it, how many times you've got it right or skipped it, and how long your word hunts took. Search, sort and filter, or show every item in the game to see what's left to find. Click a word to hear it.

<div align="center">
<img src="screenshots/discoveries.png" alt="Discoveries" width="560">
</div>

**Awards**
66 awards for speaking, streaks, word hunts, counting, mastering words and learning more than one language.

<div align="center">
<img src="screenshots/achievements.png" alt="Awards" width="560">
</div>

**Your save, your way**
Export your progress to a zip to back it up or move it to another computer, and upload it again later. Reset one language or everything, change the menu colours, and pick how often well-known words come up. The menus themselves follow your game language.

<div align="center">
<img src="screenshots/save.png" alt="Saving and moving your progress" width="560">
</div>

---

## Languages

Pick as many as you like and switch between them whenever you want. Progress is kept separately for each one. Japanese and Chinese also teach you the characters, with kana and pinyin readings along the way, and Korean teaches Hangul with romanisation.

| Language | Name | Language | Name |
|---|---|---|---|
| Japanese | 日本語 | Mandarin (Simplified) | 中文 |
| Mandarin (Traditional) | 繁體中文 | Korean | 한국어 |
| Spanish | Español | French | Français |
| Italian | Italiano | Catalan | Català |
| Portuguese (Brazil) | Português | Portuguese (Portugal) | Português |
| German | Deutsch | Dutch | Nederlands |
| Polish | Polski | Czech | Čeština |
| Swedish | Svenska | Turkish | Türkçe |
| Ukrainian | Українська | Russian | Русский |
| Kazakh | Қазақ тілі | Georgian | ქართული |
| Vietnamese | Tiếng Việt | English (UK) | English |
| English (US) | English | | |

<div align="center">
<img src="screenshots/languages.png" alt="Picking your languages" width="560">
</div>

---

## Installation

**Requirements**
- Minecraft Java Edition **1.20.1**, **1.21 / 1.21.1** or **26.3**
- [Fabric Loader](https://fabricmc.net/use/)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- A microphone, if you want to answer by voice (typing works too)

**Steps**
1. Install Fabric Loader for your Minecraft version.
2. Download the latest files from the **[releases page](https://github.com/ke-u/linguacraft/releases/latest)**:
   the LinguaCraft jar ending in your Minecraft version (e.g. `linguacraft-1.2.0+1.21.1.jar`).
3. Put these in your `.minecraft/mods` folder:
   - `fabric-api-x.x.x.jar` (for your Minecraft version)
   - `linguacraft-x.x.x+<your version>.jar`
   - `linguacraft-voices-x.x.x.jar` *(optional, recommended)*
   - `linguacraft-counting-x.x.x.jar` *(optional, needs Voices: hear numbers spoken)*
4. Launch the game, join a world and pick the languages you want to learn.

**Running a server?** Put **[LinguaCraft Server](https://github.com/ke-u/linguacraft-server)** in the server's `mods` folder (with Fabric API), not LinguaCraft itself. It's tiny and server-only. Players install LinguaCraft as above. Operators can change its settings in game under *Settings → Server*.

The first time you pick a language, LinguaCraft asks before downloading its speech model (31–50 MB for most
languages; Ukrainian 133 MB, Swedish 289 MB) and shows where it comes from. Nothing downloads unless you click
**Download**. Say no and you simply type your answers; you can download it later in *Settings → Speech models*.

---

## Controls

| Key | Action |
|:---:|---|
| **J** | Discoveries: your words, languages, awards and settings |
| **H** | Word hunts |
| **G** | Hear the current hunt's word again and show its hint (in a compete match: the word you're racing for) |
| **R** | Prompt card: hear the word again |
| **Y** | Prompt card: open it to type your answer |
| **Q** (your drop key) | Prompt card: skip it. Nothing is lost or counted, and you can pick the item up again |

Press **J** or **H** again to close that menu, or the other key to swap straight across. Esc works too.
All keys can be changed under *Options → Controls → Key Binds → LinguaCraft*.

---

## Compatibility

| | |
|---|---|
| **Minecraft** | 1.20.1, 1.21 / 1.21.1 and 26.3, each with its own jar. Same features on all of them. |
| **Windows** | Fully supported, including user names with accented or non-English letters (José, 山田...). |
| **macOS** | Fully supported on Apple Silicon and Intel Macs. macOS asks for microphone permission the first time you speak. |
| **Linux** | Supported. |
| **Launchers** | Works with the Minecraft Launcher, Modrinth App, CurseForge app, Prism Launcher and other Fabric launchers. |
| **Singleplayer** | Fully supported. |
| **Multiplayer** | Supported on any server. Prompts are a card at the side of the screen (or full screen, if you prefer) and the game keeps going. Pickups are practice on servers without LinguaCraft Server (nothing is taken unless you switch on *Drop on a miss*). |
| **Servers** | Optional: install the separate **LinguaCraft Server** add-on (server only, not LinguaCraft itself). Items then wait in the air for each player's answer, and matches, shared word hunts and night skipping are on. Players without LinguaCraft, or with a version that doesn't match, can still join and simply aren't asked. Keep the add-on up to date. |
| **Your language** | Menus follow your game language, in every language the mod teaches. Item names always use Minecraft's own translations. |
| **Other mods** | Items from other mods are asked about when that mod has a name for them in your language; otherwise they're skipped. |

---

## FAQ

<details>
<summary><b>Does it record or upload my voice?</b></summary>
<br>
No. Speech recognition runs entirely on your own computer using Vosk. Nothing you say is sent anywhere.
</details>

<details>
<summary><b>I don't have a microphone. Can I still play?</b></summary>
<br>
Yes. If there's no microphone, prompts give you a box to type the answer instead. You can also turn on
typing alongside speech in Settings.
</details>

<details>
<summary><b>It can't hear me. What do I check?</b></summary>
<br>
Open <i>Settings → Speech → Microphone</i>. Pick the mic you actually talk into (a headset rather than a
webcam, for example) and talk: the bar should go past the gold line. If it doesn't move at all, make sure
your system lets Minecraft use the microphone (Windows: <i>Privacy &amp; security → Microphone</i>, including
"Let desktop apps access your microphone"; macOS: <i>System Settings → Privacy &amp; Security → Microphone</i>).
Moving but too quiet to pass the line? Raise <b>Mic boost</b> on the same screen.
If a prompt says "Type it for now", read the orange line under it: it explains what's missing, usually a
speech model that hasn't been downloaded yet.
</details>

<details>
<summary><b>Where are the speech models stored?</b></summary>
<br>
In <code>.minecraft/config/linguacraft/models</code> (or your launcher's instance folder). If that path has
letters the speech engine can't read, such as an accented Windows user name, they're kept in
<code>C:\ProgramData\LinguaCraft\models</code> instead (<code>/Users/Shared/LinguaCraft/models</code> on a Mac),
and the download screen tells you. You can delete them any time; LinguaCraft offers to download them again.
</details>

<details>
<summary><b>Can I type in Japanese, Chinese or Russian?</b></summary>
<br>
Yes. Type in the language's own script with your system's keyboard for that language, or in Latin letters
(romaji, pinyin with or without tones, or transliterated Cyrillic). Accents are optional for languages like
Spanish or French. Tip: switch your keyboard back to English while playing, or its suggestion box pops up
when you press keys.
</details>

<details>
<summary><b>Do I need the voice add-on?</b></summary>
<br>
No, but it's a big part of the experience. Without it you'll still see every word, you just won't hear it.
</details>

<details>
<summary><b>Will I lose items if I get a word wrong?</b></summary>
<br>
By default, yes: a wrong answer destroys the item, so the words matter. If that's too harsh, turn it off in
Settings and missed items stay on the ground for you to try again a few seconds later. Crafted things follow
the same setting. On servers without LinguaCraft Server nothing is ever taken, unless you switch on <i>Drop on a miss</i>.
</details>

<details>
<summary><b>Can I use this in a modpack?</b></summary>
<br>
Yes, as long as your modpack downloads LinguaCraft from this page or its official Modrinth / CurseForge pages,
and doesn't re-upload the jar itself.
</details>

<details>
<summary><b>Will there be a Forge / NeoForge version?</b></summary>
<br>
Not right now. LinguaCraft is Fabric only.
</details>

---

## Permissions

- **Modpacks:** Yes, see the FAQ above.
- **Videos and streams:** Go for it, no need to ask. A link back is always appreciated.
- **Re-uploading:** No. Please link to this page or the official mod pages instead.
- **Voice add-on audio:** Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may
  change and share it, as long as you credit *LinguaCraft Voices by keu*.

---

## Support the mod

LinguaCraft is free and always will be. If it's helped you learn a few words and you'd like to say thanks,
you can **[buy me a coffee on Ko-fi](https://ko-fi.com/linguacraft)**. It's never expected, but always appreciated.

---

## Credits

**Made by keu**

- Speech recognition by [Vosk](https://alphacephei.com/vosk/) (Apache 2.0)
- Voices made with [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) and [Piper](https://github.com/rhasspy/piper);
  see the add-on's `NOTICE.txt` for each voice's licence
- Japanese readings by [Kuromoji](https://github.com/atilika/kuromoji), Mandarin pinyin by pinyin4j
- Item names, and other names they go by, from Minecraft's own translations

<sub>LinguaCraft © keu. All rights reserved. NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.</sub>
