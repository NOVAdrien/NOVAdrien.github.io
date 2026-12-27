---
layout: entry
title: "Networked two-player chess"
description: A client-server chess game in C, over TCP and UDP.
importance: 10
category: other
img: assets/img/projects/network-chess.png
img_position: bottom # part of the image to keep on the card
caption: "The starting position, drawn with the pieces used in the game."
stack: [C, Sockets, SDL2]
facts:
  - [When, "December 2024 to January 2025"]
  - [Where, "Polytech Sorbonne"]
  - [Course, "Computer science project"]
links:
  - ["Code on GitHub", https://github.com/NOVAdrien/ChessGame]
---

**Goal.** Let two people play chess against each other from two different computers on Linux.

**What we did**

- Wrote separate client and server versions for TCP and UDP.
- Managed the turns on the server, which relays the updated board between the two players.
- Built an SDL2 interface with moves by mouse, move validation, checkmate detection and rematches.
