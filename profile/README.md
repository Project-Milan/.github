<p align="center">
  <img src="assets/mark.svg" width="112" alt="Project Milan">
</p>

<h1 align="center">Project Milan</h1>

> **Project Milan is an unofficial, independent project. It is not affiliated with, endorsed by,
> sponsored by, or in any way connected to Microsoft or Mojang.** Minecraft is a trademark of Mojang
> Synergies AB. Nothing published here comes from either company.

Project Milan is a from-scratch rebuild of Minecraft Earth, and of the parts of Bedrock Edition it
was built on.

Minecraft Earth was developed under the codename Genoa. Milan is the city next door, destroyed in
1162 and rebuilt a few years later by its neighbours.

## Purpose

Minecraft Earth was shut down, and the people who played it lost something they enjoyed. The same
has happened to plenty of other games. This project exists to make rebuilding that kind of experience
easier for anyone who wants to try, in the spirit of the
[Stop Destroying Videogames](https://www.stopkillinggames.com) initiative.

It is also meant as reference material for generative AI tools. They cope well with the routine
parts of a rebuild and struggle with the complex ones, such as the UI frameworks, the network
protocol and the renderer. Working public domain code for those parts gives them, and the people
using them, something solid to start from.

## What gets published

The code is portable C++. None of it is Minecraft's code, and none of it was copied or adapted from
Minecraft's code: every line was written for this project. It contains no Microsoft or Mojang source
code, binaries, assets or other proprietary material.

It is published in pieces, since most of the parts are useful without the rest. Still to come,
roughly in this order:

- the older JSON UI framework
- the engine: world, actors, particles and rendering. Like OpenMW for Morrowind, or
  [Cinnabar](https://github.com/cinnabar-mc/cinnabar) for Bedrock Edition itself, it is an independent
  reimplementation written from scratch that contains none of the original code and needs the
  original game's data to run, which this project will not provide
- Genoa, the Minecraft Earth server and client

There are no dates.

Already available:

- [duomo](https://github.com/Project-Milan/duomo): a MoLang parser and evaluator
- [galleria](https://github.com/Project-Milan/galleria): a small web UI runtime for the newer
  HTML-based screens (Ore UI), built for the performance a video game needs. It runs a page's
  script, styles and lays it out, and paints it every frame into a list of rectangles and images
  for any renderer to draw
- [navigli](https://github.com/Project-Milan/navigli): the client side of the Bedrock network
  protocol. A session that connects over NetherNet and logs in, with readers and writers for the
  packets. It has no RakNet transport of its own
- [porta](https://github.com/Project-Milan/porta): the small base the other libraries share, with
  logging, environment flags, file reads and a binary stream
- [uianimation-format](https://github.com/Project-Milan/uianimation-format): documentation of the
  `.uianimation` binary format that Minecraft Earth's UI uses for timeline animations, with a
  reference parser in Python

The libraries are named after places in Milan. The Duomo is the cathedral at the centre of the city,
and its name carries the "Mo" of MoLang. The Navigli are the canals that connected Milan to the
lakes and rivers around it and carried the cathedral's marble into the city, as the protocol carries
everything between a client and a server. A porta is one of the gates in the old city walls, which
everything entering Milan passed through, as every other library passes through the shared base.
The Galleria is the glass-roofed arcade beside the cathedral, lined with shop windows, as the runtime
puts pages on show.

## Use of generative AI

This project makes heavy use of Claude and Claude Code, Anthropic's AI model and coding tool. Much
of the code, the tests and the documentation was written with them, under human direction, and
checked against how the original game behaves. Expect the kinds of mistakes such tools make, and
report the ones you find.

## Ground rules

- No game code and no game assets are in any of these repositories. The data comes from your own
  copy of the game.
- Everything written for this project is released into the public domain. No copyright is claimed
  on it. Third-party libraries bundled in a repository keep their own licences.
- Once more: this is not a Microsoft or Mojang project, and neither company has reviewed, approved
  or supported it.
