---
layout: post
title: "Building a Chess Trainer From My Own Mistakes"
date: 2026-11-29 00:00:00 +0000
last_modified_at: 2026-11-30 00:00:00 +0000
description: >-
  A small Python app that pulls my Chess.com games, runs Stockfish over them,
  and turns the moves I got wrong into spaced-repetition drills. Now a
  download for Windows and Mac.
categories: [personal]
tags: [chess, python, stockfish, side-project]
---

> **Update, 30 November 2026:** the trainer now opens on a Today dashboard,
> has an opening tree built from my games, and can update itself on Windows.
> It's also a desktop download for Windows and Mac, with Stockfish included.
> See [What's new](#whats-new).

## TL;DR

I play a lot of rapid on Chess.com and kept losing in the same ways. So I built
a trainer that learns from my own games instead of someone else's puzzle set:

- **Fetch** my games from Chess.com's public archive (no account or API key).
- **Analyse** them with Stockfish and flag every move that lost 80 centipawns or
  more.
- **Drill** those positions on a spaced-repetition schedule, so the ones I keep
  getting wrong come back sooner.
- **Review** any game with arrows, an eval graph and a plain-English reason for
  each mistake.
- **Weak areas** to show which openings, game stages and kinds of mistakes are
  costing me the most.
- **Opening tree** to follow the moves from my games and see how I scored in
  each branch.

It's a Python app with a few static pages. Training and analysis run locally;
downloading games and updates needs an internet connection. The code is on GitHub at
[LewisHyett/Chess-Trainer](https://github.com/LewisHyett/Chess-Trainer).

![The Weak areas page: worst openings, mistakes by stage and type](/assets/images/ChessTrainer/weak.png){: loading="lazy"}

## Why I bothered

Puzzle trainers are good, but the positions are random. My problem wasn't
random: I was playing the same openings and going wrong in the same places. The
Caro-Kann as Black was the obvious one. I'd play it, drift out of book around
move six, and lose a piece by move ten.

What I wanted was simple: show me the positions *I* actually reached, ask me to
find the move I should have played, and keep asking until I stop getting it
wrong.

## Today

The app now opens on a dashboard instead of dropping me straight into a drill.
It shows progress towards the 20-card daily goal, my streak, the next positions
due and any opening lines due for review. There are also links to my latest
game and the opening costing me the most points, provided I've played it at
least five times.

![Today dashboard with drill progress, upcoming cards, opening reps, biggest leak and latest game](/assets/images/ChessTrainer/today.png){: loading="lazy"}

The biggest leak links to both drills and the opening tree. It takes one click
to go from "the Caro-Kann is costing me points" to the positions or branches
where I can start working on it.

## Drills

Every mistake becomes a card. The card shows the position, the moves that led
to it and the opening it came from. You play the move on the board. Any engine
move within 30 centipawns of the best counts as right, so you're not punished
for picking the second-best of two equal moves.

![A drill: find the best move, with hint and answer buttons](/assets/images/ChessTrainer/drills.png){: loading="lazy"}

Cards are scheduled with SM-2, the same algorithm Anki started with. Get it
right and it comes back in a day, then three, then longer gaps. Get it wrong and
it comes back the same day. If I make the same mistake again in a new game, the
card becomes due straight away.

There's an opening filter too, so I can type "Caro" and drill only that.

The drills page now has a daily goal of 20 cards. A right answer flashes green
with a sound and moves on to the next card after a short pause. A wrong one
flashes red. After either answer, the trainer shows the best move in green and,
when applicable, my original game move in red, with how much worse it was.
Cards I don't want any more can be removed with one button.

## Reviewing a game

The review page steps through a game move by move. The eval bar and the graph
show who was better, and the dots on the graph mark my mistakes. At each one it
draws my move in red and the engine's move in green, and explains the
difference.

![Reviewing a game: my move in red, the better move in green, and why](/assets/images/ChessTrainer/review.png){: loading="lazy"}

Here I grabbed a pawn with 8...Qxb2. The trainer points out that 8...Qa5+ was
about 3.5 pawns better, because it gives check and attacks two pieces at once.
After my move, White just plays Rb1 and my queen is the one in trouble.

Move verdicts aren't based on raw centipawns. Each evaluation is converted to a
win probability with Lichess's logistic curve,
`1 / (1 + e^(-0.00368208 × cp))`, and the verdict comes from how much the move
cut it: a drop of 10% or more is an inaccuracy, 20% a mistake, 30% a blunder.
That way, dropping 0.7 pawns at +8.5 is ignored, but the same drop at 0.0 is
flagged.

The labels ("missed fork", "left a piece hanging", "missed capture") are plain
rules over the engine's output, not a second engine. For example, "left a piece
hanging" means the opponent's best reply captures a minor piece or better, and
"missed fork" means the best move attacked two or more pieces worth 3+ (or the
king). They're crude, but right often enough to be useful.

From any position in a review you can add it to drills, save a move to your
repertoire, explore the position, or play on against Stockfish. Press **M** to
jump to the next mistake; it skips book moves, so it lands on the moves that
matter.

### Explore from here

Explore turns the review board into an analysis board at that position. You can
move pieces for either side, and the panel shows Stockfish's top three moves
with their evaluation and the first six moves of each line. Click a line to play
it, or drag any move to see what the engine thinks of it.

![Exploring the position before 8...Qxb2: Qa5+ at +0.8 against Qd6 at +2.2](/assets/images/ChessTrainer/explore.png){: loading="lazy"}

This is where 8...Qxb2 stops being an abstract "mistake". Qa5+ keeps it at +0.8
for White. The next-best moves, Qd6 and Qd8, are already +2.2 and +2.7.
Positions you explore here are cached, so going back to them later is instant.

### Play on vs Stockfish

Play on takes the position and lets you finish the game against Stockfish
instead. You get one side and the engine answers every move. I use it to check
I understand *why* the better move was better, by playing it and seeing whether
I can keep the advantage.

![Playing on with 8...Qa5+ instead; Stockfish answers 9.Nc3](/assets/images/ChessTrainer/playon.png){: loading="lazy"}

Here I played the move I should have, 8...Qa5+, and Stockfish blocked with
9.Nc3.

## Analysis board

There's also a standalone analysis board, opened from a button on the Review
page, for positions that aren't from one of my games. It works the same way as Explore: top three lines, arrows on the
board for each, an eval bar, and the opening name once the position is in the
opening book. Nothing on this board is saved to the database.

![The analysis board after the Caro-Kann Classical: Nc5, Ng3 and Qf3 with their lines](/assets/images/ChessTrainer/analysis.png){: loading="lazy"}

The opening names come from the
[lichess-org/chess-openings](https://github.com/lichess-org/chess-openings)
dataset, bundled with the app, so it knows this is the Caro-Kann Classical
without asking anything online.

## Weak areas

This is the page that changed how I practise. It ranks openings by *points lost
compared with scoring 50%*, so an opening I play often and do badly in ranks
above one I played once and lost.

It told me three things straight away:

1. The Caro-Kann as Black was my worst opening: 34% from 16 games.
2. I make more mistakes in the middlegame than in the opening.
3. My most common slip by far is leaving a piece hanging.

None of that was a surprise once I saw it, but I hadn't put numbers on it
before. It also tracks time trouble (am I worse with under 30 seconds?), repeated
mistakes, and the moves I've marked as my repertoire.

## Opening tree

Weak areas tells me *which* opening is hurting; the opening tree shows me
where my games go from there. I choose whether I'm playing White or Black and
click through the moves played in my own games. Each branch shows its game
count, win/draw/loss bar and my score, with a draw counting as half a point.

![Opening tree after 1.e4 c6, showing the Caro-Kann replies and results from my games](/assets/images/ChessTrainer/tree.png){: loading="lazy"}

After 1.e4 c6, I've scored 63% in four games where White played 2.d4, but lost
all three where White played 2.Nf3. That's a small sample, not a verdict on
either move, but it's a useful place to look. Scores turn red below 40% and
green at 60% or above once a branch has at least three games.

I can search for an opening I've played by name, jump to it, and open the
position on the analysis board to see what Stockfish recommends.

## Opening reps

For openings I don't know yet, there's a reps page with the main line of nine
popular openings, ten moves deep. Each rep starts from move one: you play what
you've learned so far, then one new move is explained. The hint highlights the
piece to move rather than giving the move away.

![Opening reps: the first move of the Caro-Kann Classical as Black, and how my games have gone in it](/assets/images/ChessTrainer/reps.png){: loading="lazy"}

Learning a line once isn't enough, so reps now have their own schedule:

- **Review:** a learned line comes back after 1, 3, 7, 21 and 60 days. A slip
  resets it to tomorrow. Due lines are listed first and linked from Drills.
- **Your games:** shows where my own games left the line, with a drill for
  that move.
- **Sidelines:** the opponent leaves the main line, using moves from my games
  and the opening book, and Stockfish judges my answer.
- **Your repertoire:** any move I star in a game review becomes a line I can
  rep.
- **Weak spots:** moves I miss turn red, and "Practise your weakest move" runs
  just that part of the line.
- **After the line:** a short plan for the middlegame and a button to play on
  against Stockfish.

## How it works

| Step | What happens |
|---|---|
| **Fetch** | Reads the monthly archives from `api.chess.com/pub/player/<user>/games/archives` and saves each game, my colour, the result and the opening to SQLite. Only new games are downloaded. |
| **Analyse** | Replays the opening of each game with [python-chess](https://python-chess.readthedocs.io/) and asks Stockfish for the top three moves in every position where it's my turn. Evaluations are cached per position, so openings I play often get quicker. Positions where I was already losing by 2.5 pawns are skipped as noise. |
| **Report** | Groups games by opening family and colour, ranks them by points lost, and lists positions where I've made the same mistake more than once. |
| **Serve** | A small FastAPI app serves the pages and a JSON API. The board is [chessboard.js](https://chessboardjs.com) with [chess.js](https://github.com/jhlywa/chess.js) for move rules, bundled so it works offline. |

Starting it is a double-click. It fetches and analyses any new games in the
background, so the drills are always up to date. Opening names from Chess.com
are tidied ("Caro-Kann" rather than a long slug) and grouped by family, so the
Weak areas page doesn't split one opening into five rows.

On a first download the app uses my newest 600 games by default; later syncs
fetch new games. Analysis is also limited to the newest 600. I can change that
under **Your games** on the Drills page, or set it to `0` for all games. The
limit keeps the first run manageable without deleting games already saved.

### Engine settings

Everything runs through one small wrapper around
`chess.engine.SimpleEngine` with Stockfish on 2 threads and a 128 MB hash. The
depth depends on the job:

| Where | Depth | Lines (MultiPV) | Notes |
|---|---|---|---|
| Opening analysis (drill cards) | 14 | 3 | First 24 plies (12 moves) of each game. Configurable with `--depth` and `--plies`. |
| Full game review | 12 | 1 | Every move of every game, for the eval graph, verdicts and labels. |
| Explore and analysis board | 14 | 3 | Up to 5 lines on request. |
| Play on vs Stockfish | 12 | 1 | The engine's reply to each of your moves. |

The API caps depth at 18 so a stray request can't tie the engine up.

Depth 12 to 14 isn't strong by engine standards, but it's plenty for club-level
mistakes. If I'm dropping a knight, depth 12 sees it. It also keeps analysis
quick enough to run in the background every time the app starts.

The other numbers that matter:

- **Mistake threshold for drills: 80 centipawns.** The loss is the best move's
  score minus the played move's score, with both clamped to ±1000 so a missed
  mate doesn't skew the stats.
- **Accept margin: 30 centipawns.** Any of the top three moves within 30 cp of
  the best is accepted in a drill.
- **Lost-position cutoff: 250 centipawns.** If I was already down 2.5 pawns, the
  move isn't turned into a drill.
- **Book moves.** A move that's in the opening book is only flagged if it
  loses 100 cp or more, so I'm not drilled out of mainline theory because the engine
  slightly prefers something else at depth 14.

### Caching

Evaluations are stored in SQLite keyed by the position's EPD (the FEN without
the move counters), along with the depth they were searched at. A lookup only
counts as a hit if the cached depth is at least the depth asked for and it has
enough lines. Because the same openings come up again and again, most of the
first ten moves of a new game are cache hits. The database currently holds about
8,700 cached positions from 109 games.

### Scheduling

The drills use plain SM-2. Grade 3 to 5 is a pass. The first pass comes back in
1 day, the second in 3, then the interval is multiplied by the card's ease
factor, which starts at 2.5 and can't drop below 1.3. A fail resets the card and
it comes back the same day. Making the same mistake again in a new game makes
the card due straight away.

## What's new

Since I first wrote this, the trainer has gone from "run a batch file" to an
app anyone can download. The latest additions are the
[Today dashboard](#today), [opening tree](#opening-tree), a game limit and
automatic Windows updates.

### Download it

Get the latest version from the
[Releases page](https://github.com/LewisHyett/Chess-Trainer/releases/latest).
Stockfish is included, so there's nothing else to install.

- **Windows 10 or 11:** download `ChessTrainer-Windows.exe` and double-click
  it. The app isn't code-signed, so Windows may say "Windows protected your PC".
  Click **More info**, then **Run anyway**.
- **Mac with Apple Silicon:** download `ChessTrainer-macOS.zip`, unzip it and
  drag **Chess Trainer** to Applications. The first time, macOS blocks it: go to
  **System Settings → Privacy & Security** and click **Open Anyway**.

Then enter your Chess.com username on the Drills page.

### Desktop app

The trainer now opens in its own window instead of a browser tab, using
[pywebview](https://github.com/r0x0r/pywebview). The Windows download is a
single file built with PyInstaller; the Mac download contains an app bundle.
Only one copy runs at a time, it remembers its window size, and Stockfish
starts without flashing a console window.

Games and progress live in `%LOCALAPPDATA%\ChessTrainer` on Windows and
`~/Library/Application Support/ChessTrainer` on a Mac, so updating the app
keeps them. Reps progress and the theme and sound settings are stored in the
same database.

On Windows, the app checks for a newer release at startup and downloads it in
the background. Once the app closes, it swaps in the new executable, ready for
the next launch. The Mac version still needs to be downloaded from Releases.

### Releases on every push

A GitHub Actions workflow builds both downloads whenever I push a code change
to `main`. It downloads Stockfish 19, checks its checksum, bundles it with its
GPL licence, and publishes a release numbered `v1.0.N`. Pushes that only change
docs are skipped.

### Smaller things

- Every page has a theme toggle, a sound toggle and a keyboard shortcuts panel.
- A banner says so if Stockfish can't be found, instead of failing quietly.
- Drills show the move I actually played in the game as well as the best move.
- Weak areas has one button per tip, a "No clear tactic" label for mistakes
  that don't fit a pattern, and hides the drilling chart until there are three
  days of data.

## What's next

- Drill whole lines rather than single positions.
- Swap SM-2 for FSRS, which schedules reviews better.
- Weight mistakes by time control, since a blitz blunder means less than a rapid
  one.

Mostly, though, I need to stop hanging pieces.
