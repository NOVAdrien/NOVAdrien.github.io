---
layout: entry
title: "Networked two-player chess"
description: A client-server chess game in C, over TCP and UDP.
importance: 10
category: other
img: assets/img/projects/network-chess.jpg
caption: "A game in progress, with one window for each player."
stack: [C, Sockets, SDL2]
facts:
  - [When, "December 2024 to January 2025"]
  - [Where, "Polytech Sorbonne"]
  - [Course, "Computer science project"]
  - [Team, "Mohamed Saad El Abbadi and me"]
links:
  - ["Code on GitHub", https://github.com/NOVAdrien/ChessGame]
---

**Goal.** Let two people play chess against each other over a network, on Linux.

**What I built**

- Separate client and server versions for TCP and UDP.
- A server that manages the turns and relays the updated board between the two players.
- An SDL2 interface with moves by mouse, move validation, checkmate detection and rematches.
- The special moves: castling, en passant and promotion.

The game was tested with two players on the same machine.
