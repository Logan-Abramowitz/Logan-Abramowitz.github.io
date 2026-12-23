---
layout: project
title: Deep Minesweeper
description: CS 3110 Final Project
technologies: [OCaml, Functional Programming, Abstract Data Types, Recursion, Unit Testing]
image: /assets/images/deep-minesweeper-cover.png
---

During the fall semester of 2024, I took Data Structures and Functional Programming (CS 3110) at Cornell University. Throughout the semester, we learned how to approach programming problems from a functional programming perspective using OCaml. For our term project, we were tasked with developing a substantial application that showcased the various programming concepts we had learned throughout the course. I worked with a partner over the latter half of the semester to develop Deep Minesweeper, a three-dimensional variation of the traditional game of Minesweeper.

Our idea was to take the fundamental logic of Minesweeper and see how we could adapt it to a three-dimensional environment. Rather than having a single layer of blocks, our game featured multiple layers that the player would progressively dig through. This meant that instead of having up to eight neighboring blocks, each block could now have up to 26. We also introduced several new mechanics to account for this additional dimension. Players could poke a block to reveal the number of surrounding mines, dig through a block to access the one beneath it, flag a suspected mine, or defuse a mine to safely dig through it. To make the game more challenging, we limited the number of defuse attempts available to the player.

To implement the game, we represented the board as a three-dimensional array of blocks and separated our code into modules responsible for individual blocks, the overall board, and the graphical interface. We made use of abstract data types, pattern matching, and recursion throughout the project. One particularly interesting application of recursion was automatically revealing or digging through neighboring blocks that had no surrounding mines, which became considerably more complex with the addition of a third dimension. We also developed a suite of unit tests using OUnit to test the functionality of our game logic independently of the graphical interface.

Using OCaml's Graphics library, we created an interactive graphical interface that displayed the world from a top-down perspective. We assigned different colors to each layer so that players could easily distinguish between blocks at varying depths. We also incorporated varying difficulty levels, configurable board dimensions, and animations for different game outcomes.

By the end of the semester, my partner and I had developed a playable game with a codebase exceeding 800 lines, to which we contributed roughly equally. I was very happy with how the project turned out, especially considering that this was my first semester working with a functional programming language. Beyond learning how to develop a larger application in OCaml, this project gave me valuable experience collaboratively designing, organizing, testing, and debugging a substantial codebase.

If you are interested, feel free to check out our [source code on GitHub](https://github.com/LondonVision/Deep-Minesweeper).