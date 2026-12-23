# Robo Spelling Chomp

A browser-based spelling game inspired by the classic Word Munchers. Steer a robot around a grid, eat the correctly spelled words and dodge the enemies.

**[▶ Play the game](https://maleahmonique.neocities.org/)**

![Gameplay](https://res.cloudinary.com/l5rpfuut/image/upload/v1797813488/Screenshot_2026-12-20_at_7.31.14_PM.png)

## Why I Built It

Spelling can be difficult for my son. I used Word Munchers as a kid to improve my own spelling and wanted him to play it too, but it's no longer available. So I challenged myself to build something similar using AI prompting in Claude Code.

My son, Titus, was my collaborator and playtester. He asked for a variety of robots with different designs and abilities, and threats with different strengths to make the game more exciting.

## Features

- **10 playable robots**, each with a unique design and power, such as Freeze, Shield or Rocket Jump
- **10 threats** with their own behaviors, from a teleporting ghost to a mine layer
- **3 game types:** Spot the Spelling, Hear the Word and Category Rules
- **2 movement styles:** one box per press, or continuous arcade-style movement
- **3 threat settings:** Off (calm practice), Slow and Normal
- **Audio and display options:** toggle sound effects, have words spoken aloud, and show or hide each word as it's read
- **Game mechanics:** levels, streak scoring, bonus lives, boosts and safe squares
- **Learning support:** practice rounds for missed words
- **Flexible play:** keyboard or click/tap controls, with a layout that adapts to small screens
- **Saved progress:** your word list and best score are stored in the browser

## Getting Started

Play it [online](https://maleahmonique.neocities.org/). The whole game runs from a single HTML file, with progress saved in your browser.

## Adding Your Own Spelling Words

Type or paste a list into the word box, or start with the sample list. Enter one word per line, up to 20 words per list. Every word is used before any repeats.

| To do this | Format | Example |
|---|---|---|
| Add a word | One word per line | `receive` |
| Choose the wrong spellings (Spot the Spelling, Hear the Word) | Add them after a colon | `receive: recieve, receeve` |
| Add a sentence (Hear the Word) | Put it after a bar | `their \| It is their house` |
| Group words (Category Rules) | Headings that start with `#` | `# Words with ie` |

If you don't choose wrong spellings, the game invents them.

## Screenshots

| Home Page | Game Setup |
|---|---|
| ![Home page](https://res.cloudinary.com/l5rpfuut/image/upload/v1797813443/Screenshot_2026-12-20_at_7.30.35_PM.png) | ![Gameplay setup](https://res.cloudinary.com/l5rpfuut/image/upload/v1797813499/Screenshot_2026-12-20_at_7.30.52_PM.png) |

## Built With

AI prompting with [Claude Code](https://claude.com/claude-code).

**Skills practiced:** AI-assisted development, prompt writing, iterative design, user testing and educational game design.

## Playtester Feedback

> "Robo Spelling Chomp is a good game. My favorite part is that the robots and threats have special abilities."
> — Titus Slade, Gameplay Tester

- Titus has played several sessions of about an hour each.
- He prefers playing on the phone because it feels "easier."
- As an auditory learner, he likes the "Hear the word" setting best.
- He finds the home screen can be a bit "too much," so instructions and features need to be pared back.

## Challenges

Recreating the flow of the gameplay has been the hardest part. I haven't played Word Munchers since the '90s, so I prompted from muscle memory. I tried different play modes and specific behaviors. Arcade style feels closest, but its fluidity can be improved.

## Roadmap

- [ ] Simplify the home screen
- [ ] Make arcade-style movement more fluid
- [ ] Add a "boss fight" enemy that appears after beating a certain level

## Author

**Maleah M. Slade**
[GitHub](https://github.com/MaleahSlade) · [LinkedIn](https://www.linkedin.com/in/maleah-m-slade/)
