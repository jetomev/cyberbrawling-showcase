# Cyberbrawling my way to love!

<img alt="Built by a human and an AI" src="https://img.shields.io/badge/built%20by-human%20%2B%20AI-f9e2af?style=flat-square&labelColor=313244"> <img alt="Platform: Linux" src="https://img.shields.io/badge/platform-Linux-lightgrey?style=flat-square&labelColor=313244"> <img alt="Status: in development" src="https://img.shields.io/badge/status-in%20development-89b4fa?style=flat-square&labelColor=313244">

**A side-scrolling street brawler for Linux, from Kognog Labs.** The mob has taken the one you love. You fight your
way through ten levels of neon streets, rooftops and warehouses to get them back, with your fists, your feet and
whatever the thugs drop.

> 🖥 **Where it runs:** **Linux** (any distribution; made on KognogOS, which is based on Arch Linux) · **a desktop is
> needed** (any desktop, X11 or Wayland) · **it does not run on a plain text console** (a tty), because it is a
> graphical game. Keyboard or game pad.

This page shows the game. The game itself is not here: no code, no art files, no game files. It will be sold on
Steam, and it ships with KognogOS 1.0.

![Level 1, Neon Row: a fight on a rainy neon street](screenshots/01.png)

## The game

- **Pick your hero**, a man or a woman. The mob kidnaps their partner, and the rest is the rescue.
- **Ten levels** that grow upward as you go: one street at first, then two and three floors with ladders and
  stairs, a tower to climb, and a boss waiting at the top of each part of the city.
- **Hand to hand.** Punches and kicks high, middle and low, three-hit combos with a finisher, blocks, counters,
  sweeps, rolls and flying kicks.
- **Every weapon is taken from an enemy.** Bats, pipes, wrenches, sticks, knives, swords. You keep them, switch
  between them, and they wear out.
- **Every enemy has their own trick** and their own way to be beaten: a riot shield you walk around, a skater who
  dodges slow weapons, a grabber you punch your way out of, a knife fighter who parries.
- **No blood, but it hurts.** Pain shows as bruises, black eyes, swelling and broken arms and legs, on the hero and
  the enemies alike.
- **The story is told as a short voiced film** before the first fight and after the last, with captions.
- **Three ways to play:** the story, a harder mode, and a boss rush through every boss on three lives.
- It starts bright, neon and fun, and gets darker and grittier the deeper you go.

![Level 4, The Pit: an underground gym, and a heavy who hits hard](screenshots/02.png)

![Level 7, The Power Plant: a skater down, dizzy from a kick](screenshots/03.png)

![Level 9, The Tower: the climb up the boss's tower](screenshots/04.png)

## Where it stands

All ten levels can be played from start to finish, with the painted fighters, streets and objects in. A computer
player fights every level to check it can be won, and more than 660 automated tests guard the rest. Still to come:
more of the painting (weapons in the hand, some moves), and polish from play-testing.

- **Finished:** by March 2027.
- **Steam:** planned for 2027, Linux first. The store page comes once the game is finished.
- **KognogOS 1.0:** the game ships with it (April 2027).

## How it is made

A human and an AI, working together from the first line. Every decision is written down the day it is made, with
the reason, and nothing goes into the game until the human has looked at it and said yes.

**[jetomev](https://github.com/jetomev)** (Kognog Labs): the idea, the story, the direction, every pick, and the
play-testing · **Claude (Anthropic)**: co-developer, the code, the game's systems, the music and sound made by our
own scripts, and the story text, written together.

The pictures (streets, objects, weapons and the painted fighters) were made with the ChatGPT image tool (OpenAI) and
the Gemini image tool (Google). Each one was reviewed and picked by hand before it went in. The story's voice is the
open-source Kokoro text-to-speech model. The game makes nothing with AI while you play, and it has no online parts.

Made with the [Godot Engine](https://godotengine.org).

*Claude and Claude Code are trademarks of Anthropic. Kognog Labs is not affiliated with or endorsed by Anthropic.*

## About this page

The text and screenshots on this page are © Kognog Labs LLC, shared under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), the same licence as the game's art. The game's
source is not public yet.
