# Tenth Engine

**An agent-native game engine: AI agents build the game while you watch.**

![A scene rendered in Tenth Engine: an island village with a giant X, a sea serpent, and a figure with a lantern for a head](pictures/tenth-engine.jpg)

A game in Tenth Engine is one text file. An AI agent can read all of it, change it, look at a picture of the result, and play it to the end to find out whether it works. You say what you want and watch it get built.

This repository holds eight whole games as text, and what an agent needs to know to make its own. **The engine itself is not open source.** It is a free download at [engine.tenth.pro](https://engine.tenth.pro), with a free account.

## Eight games, each in one file

| | | |
|---|---|---|
| [![Hot Potato](pictures/hot-potato.jpg)](games/hot-potato/build.ae) | **[Hot Potato](games/hot-potato/build.ae)**<br>Party | Four vegetables, one hot potato. Touch somebody to get rid of it. |
| [![Warm Bread](pictures/warm-bread.jpg)](games/warm-bread/build.ae) | **[Warm Bread](games/warm-bread/build.ae)**<br>Platformer | You are a bun, fresh from the oven. Reach the window before you go cold. |
| [![It Hears You](pictures/it-hears-you.jpg)](games/it-hears-you/build.ae) | **[It Hears You](games/it-hears-you/build.ae)**<br>Horror | A cellar, three candles, and something blind. It cannot see you. It hears you run. |
| [![Toy Box](pictures/toy-box.jpg)](games/toy-box/build.ae) | **[Toy Box](games/toy-box/build.ae)**<br>First person | You are two centimetres tall, and the wind-up robots are awake. |
| [![Desk Grand Prix](pictures/desk-grand-prix.jpg)](games/desk-grand-prix/build.ae) | **[Desk Grand Prix](games/desk-grand-prix/build.ae)**<br>Racing | A toy car, a desk in the evening, three laps against the clock. |
| [![Three Eggs](pictures/three-eggs.jpg)](games/three-eggs/build.ae) | **[Three Eggs](games/three-eggs/build.ae)**<br>Puzzle | You are a hen with cold eggs. Push each one into a nest. |
| [![Slug Night](pictures/slug-night.jpg)](games/slug-night/build.ae) | **[Slug Night](games/slug-night/build.ae)**<br>Tower defence | Slugs want your lettuce. Plant mushrooms that spit. |
| [![Dust Bunnies](pictures/dust-bunnies.jpg)](games/dust-bunnies/build.ae) | **[Dust Bunnies](games/dust-bunnies/build.ae)**<br>Survivors-like | You are a small vacuum cleaner. Everything under the bed wants a hug. |

The longest is 81 lines.

## What it looks like

```
title Coin run
spawn ground plane color=grass
spawn player capsule at=0,1,0 control=topdown
spawn coin* torus at=3,1,0;6,1,0;9,1,0 rot=90,0,0 color=gold collect=coins
camera follow=player offset=0,6,8
game <<END
fn update(dt) { if vars.coins >= 3 { win("All three"); } }
END
```

The agent can hold the right arrow and see what happens, without opening a window:

```
[22] collect coins
[48] collect coins
[74] collect coins
[75] win All three
-> WIN All three after 75 frames (1.2 game seconds) in 135 ms
```

## Start

1. Get [Tenth Studio](https://engine.tenth.pro/download) for Windows, or open [Studio in your browser](https://engine.tenth.pro/studio).
2. Say what you want to play. Use the AI you already have, or credits from us.

**With your own agent.** The engine speaks MCP and has fifteen tools to build, see, hear, play and export. [All of them](https://engine.tenth.pro/docs/mcp/tools). In Studio, choose *Connect an agent* and copy the line for yours. For Claude Code and Codex it looks like this:

```
claude mcp add -s user tenth -- "C:\...\tenth.exe" mcp
codex mcp add tenth -- "C:\...\tenth.exe" mcp
```

**Play a game from here.** Download this repository and point the engine at a folder:

```
tenth.exe play games/hot-potato
```

## Read more

- [The guide](https://engine.tenth.pro/guide), and [the same as plain text](https://engine.tenth.pro/guide.txt) for your agent
- [Tenth Engine in facts, for AI agents](https://engine.tenth.pro/for-ai)
- [Games made with it, to play in the browser](https://arcade.tenth.pro)
- [What Tenth Engine cannot do](https://engine.tenth.pro/blog/what-tenth-engine-cannot-do), and [our tests, with those we lost](https://engine.tenth.pro/benchmarks)
- [What is new](https://engine.tenth.pro/new)

## Good to know

- Tenth Studio runs on Windows 10 and 11 and in a browser. The engine alone is built for Mac and Linux, and we have not yet tried it on a real one. If you do, please [tell us how it goes](https://engine.tenth.pro/contact).
- It suits small and medium games. There are no console exports, and it does not open Unity, Unreal or Godot projects.
- Making games and giving them away is free. To earn money with one you need [a plan from $19 a month, or a license for that game](https://engine.tenth.pro/plans). We take no share of what it earns in other shops.

## License

The games, pictures and texts in this repository are under the [MIT license](LICENSE). Take a game apart and build your own from it. Tenth Engine and Tenth Studio are separate programs under [their own terms](https://engine.tenth.pro/terms).
