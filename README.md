# End Sector (PlayStation) English translation v1.0.1

An unofficial fan translation patch for **End Sector** (エンドセクター).
It contains only the changes to the game's disc image, not the game: you need your own disc image
of **End Sector (Japan)** (SLPS-01584).

End Sector is a card battle adventure. In the autumn of 1959 a timid schoolboy opens a book, and
inside it he becomes someone else: a village boy who sets out as a Deck Master, a duelist whose
cards summon monsters and cast magic in real-time battles, to find his father. Each night he reads
one more chapter, and each chapter is named after one of the 22 Major Arcana of the tarot. The 22
chapters branch into different routes, so a single playthrough goes through up to 12 of them,
depending on your choices.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/end-sector-psx-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt) · [Fan guide](https://endsector.pages.dev)

<p align="center">
  <img src="screenshots/01-title.png" height="300" alt="The title screen: the End Sector logo, 'PUSH START BUTTON' and '(C)1998 ASCII / Märchen Breaker'.">
</p>

## Progress

Version 1.0.1: the story, the battles, the cards, the menus and the pictures with text are translated.

| Area | Status | Details |
|---|---|---|
| English text system | Done | Proportional English fonts in every part of the game. The story is drawn word by word on the game's 640-pixel story screen |
| Story | Done | All 22 tarot chapters, every route, every ending and the true ending |
| Name entry | Done | A new letter board (upper and lower case, digits and punctuation), with up to 8 letters for the first name and 8 for the family name |
| Battles | Done | Opponents' speech, the battle tutorials, commands, card names, help windows and results |
| Cards | Done | All 381 cards: names, help texts and the Card Museum's anecdotes |
| Menus and system text | Done | Title menu, Card Garage, deck editor, Card Shop, Card Museum, Battle Arena, options, save and load, memory-card messages |
| Pictures with text | Done | Chapter title cards, episode strips, next-chapter previews, battle pop-ups, arena and garage labels |
| Staff roll | Done | Every heading and name |
| Tested on | DuckStation | |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 23 September 1998, Japan only (re-released in the ASCII Casual Collection, 2000) |
| Players | 1 or 2 (two-player battles and card trades in the Battle Arena) |
| Publisher | ASCII |
| Developer | Märchen Breaker |
| Planning and general director | Makoto Maeda |
| Script and world design | Shinya Nagatomo |
| Music | Toyokazu Nagaishi (Team X-Fade) |
| Platform | PlayStation |
| Product code | SLPS-01584 |

It was never released outside Japan.

**The story.** The game has two layers. In the frame story it is 1959, and a timid schoolboy reads
a book one chapter a night. Inside the book he is a village boy who wears the Deck Master Crest,
trains with the great magician Sara and heads west with his childhood friend Mitty to find his
father.

**How it plays.** Between the chapters of the story you fight card battles. Each Deck Master stands
on a 3 by 3 field and holds five cards. Cards cost mana, which refills over time. You can have up
to three monsters out, cast spells, give items to your characters and play formations. Everything
happens in real time: each character fills its own Turn Gauge and then carries out your command.
A hit on the opposing element does extra damage (Fire and Water are opposites, and so are Wind and
Earth). Every card has a personality, and a monster far from your own personality costs more mana,
or even turns on you.

**Routes and endings.** Your choices push the hero's hidden personality towards Logos (reason) or
Pathos (instinct), and that decides which chapters you play: the Logos, Nature or Pathos route, and
then the Justice or the Judgement ending. A playthrough has 11 or 12 chapters. Your cards carry
over to the next playthrough, and once you have seen both endings a hidden true ending can be
reached.

**Two players.** The Battle Arena has local multiplayer. In the Colosseum two players, each with a
controller and their own memory card, fight with the decks they have built, and the winner can take
cards from the loser. In Card Trade two players swap cards, or cards for gold. On your own you can
fight the computer in the Proving Grounds.

**The cards.** 381 cards: monsters with their own battle sprites and voices, spells, items and
formations, drawn by a long list of illustrators, among them Ayami Kojima and Chiho Saito. Win them
in battle, get them from the story, buy them in the Card Shop, and read about them in the Card
Museum.

## Screenshots

| | |
|---|---|
| ![Name entry: 'Thou, tell me thy name.' with the letter board, first name 'Kou' and family name 'Honor'.](screenshots/02-name-entry.png) | ![The chapter title card: 'Episode 1', '~1st THE MAGICIAN~', 'Courage Lights the Eyes', 'Featured Deck Master: Sara, the Great Magician'.](screenshots/03-chapter-title.png) |
| ![Sara: '"Your name, boy?" "My name is Kou Honor."'](screenshots/04-sara.png) | ![Thunder Crack in the battle tutorial: '"Then start by trying whatever you can!"'](screenshots/05-try-whatever.png) |
| ![A voice from above: '"O child of the Wheel of Fortune, you who govern the fate of the Fool... Put that bracelet upon your left arm and open that book!"'](screenshots/06-voice-from-above.png) | ![A hand of cards in battle, with Hawkman Stranger selected.](screenshots/07-card-hand.png) |
| ![Gnome Monk lands a 'Critical!' hit.](screenshots/08-critical.png) | ![Thunder Crack arrives: '"Lady Sara, it's been a long time. So this kid's my opponent today? Name's Thunder Crack."'](screenshots/09-thunder-crack.png) |
| ![A new card: Gnome Monk, 'Add it to your Card File?'](screenshots/10-new-card.png) | ![Before a Battle Arena fight: YOU versus Elf Bard.](screenshots/11-versus.png) |
| ![Kou raises a card to summon a monster.](screenshots/12-summon-card.png) | ![The opponent's Elf Bard plays her harp.](screenshots/13-bard-song.png) |
| ![A monster card's sheet: Hawkman Stranger, with its LIFE, MANA, STR, DEF, INT and AGI.](screenshots/14-card-sheet.png) | ![Two players in the Battle Arena's Colosseum: Player 1 'Kou', and 'Please insert a controller' for Player 2.](screenshots/15-two-players.png) |
| ![The title menu, a fan of cards, with Battle Arena raised.](screenshots/16-title-menu.png) |   |

## A new fan guide

**[endsector.pages.dev](https://endsector.pages.dev)** is a newly created guide to the game made
alongside this translation. It is meant to help you play: an easy-to-use, searchable place to look
up a card, a Deck Master, a rule or a chapter quickly while you play. It uses the patch's English
names, with the Japanese beside them:

- How to play: how a battle works, your first hour, and every battle rule with its numbers.
- Every card: what it does, its stats at every level, its abilities, who can use it cheaply, and
  every way to get it, easiest first, with the chances.
- View every monster and Deck Master sprite and battle animation for each state (Idle /
  Hit / Defeated, etc).
- The audio clips from the game for each card and Deck Master, with an English translation of the
  spoken lines.
- Every Deck Master: where you fight them and the deck they use.
- Every chapter in play order: the walkthrough, the choices and how far each one moves your
  personality, how you reach it, and the routes.
- The endings, and a short checklist for the true ending.
- Tips and secrets, Card Shop stock by chapter, Battle Arena prizes, and a glossary.

Its data was taken from the game itself: the stats, prices, shop stock, gifts and rule tables were
read from the disc, and the game's own program was examined to see what it does with them.

## How to Patch

Short version: patch your `End Sector (Japan).bin` with the `.xdelta` file, save the result as
`End Sector (English).bin`, and open it with `End Sector (English).cue` from the zip.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so boot the game fresh instead.

## About this translation

**The game is the authority.** Names, terms and numbers come from the game's own script and data.
Card names use the English printed on the game's own card art where it has one.

**Tone.** The book's world speaks like a fairy tale and the frame story like a schoolboy of 1959.
Each character keeps a voice of their own, and lines that call back to earlier lines use the same
words.

**Names.** Given name first. The default hero is Kou Honor, and you can rename him.

## What is in English

- The whole story: all 22 chapters, every route, the endings, the true ending and the epilogue,
  and the frame story between the chapters.
- Every choice menu.
- The name-entry screen.
- Battles: the opponents' speech, the tutorials, the commands, card names, help windows and the
  results.
- All 381 cards: their names, help texts and Card Museum anecdotes.
- The Card Garage, the deck editor, the Card Shop, the Card Museum and the Battle Arena.
- The title menu, options, save and load, and the memory-card messages.
- Pictures with text: the chapter title cards, episode strips, next-chapter previews, battle
  pop-ups, and the arena and garage labels.
- The staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the rules, the cards, the story or the balance was changed.

- New proportional English fonts, and the code that draws them, for the story, the battles and the
  menus.
- The story is drawn word by word. A page too long for the screen is split into two pages instead
  of scrolling.
- The name-entry board is new: Latin letters, digits and punctuation instead of kana.
- The secret names are now in English. See [endsector.pages.dev](https://endsector.pages.dev) for
  how to spell them.
- The Card Museum, the Card Garage's help ticker and the staff roll were re-spaced for English.
- Files that grew were moved to new sectors added at the end of the disc image, so the patched
  image is about 4 MB larger than the original. Nothing else on the disc moves.

## Not translated

- Japanese lettering inside a few card illustrations (sound effects and calligraphy that belong to
  the artwork).
- The short spoken battle cries of the monsters and Deck Masters (one to four seconds each). The
  original has no subtitles for them either, so the game plays them in Japanese. They have been translated
  on the fan guide instead at [endsector.pages.dev](https://endsector.pages.dev): each card and Deck Master page gives the
  English of every spoken line, with the Japanese beside it. The story has no voice acting, and the
  announcer calls the card names in English already.
- The original game's own English. Some of it is badly worded, such as a few of the English card
  names printed on the card art, and the announcer sometimes reads it out poorly. This has been left
  as it is.

## Known issues

- A save made with the Japanese game stores the hero's name in kana, which the English version
  cannot show. Start a new game.

If you find a problem, please open an issue and say where in the game, in which chapter and on
which route it happened.

## Technical

- The patch changes one file, the disc image's `.bin` (a single data track). The patched image is
  about 4 MB larger than the original (689,244,192 bytes).
- The patch is made against the image with the checksum in [INSTALL.md](INSTALL.md) and will not
  apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so boot the game
  fresh after patching. In-game saves on a memory card work.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-12-09 | Fixed a story choice where one option did not appear, and garbled text in the message history |
| v1.0 | 2026-12-02 | First release. Full story, battles, cards, menus, pictures with text, staff roll |

## Thanks

The fan guides at endsector.o-oku.jp and on GameFAQs are great and were used to check our reading
of the game, however, the new guide site, [endsector.pages.dev](https://endsector.pages.dev), goes
into more detail and corrects a few inconsistencies in them, checked against the game's own data.

---

This is an unofficial, non-commercial fan work. End Sector and everything in it belong to their
owners. The patch contains no game data that can be used without an original disc image.
