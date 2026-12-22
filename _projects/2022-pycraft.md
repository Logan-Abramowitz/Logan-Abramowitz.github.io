---
layout: project
title: pyCraft
description: CMU 15-112 Term Project, Summer 2022
technologies: [Python, Object-Oriented Programming, Procedural Generation, Recursion, Event-Driven Programming]
image: /assets/images/pycraft-cover.png
---

During the summer of 2022, while still in high school, I attended a six-week summer program at Carnegie Mellon University, where I took 15-112: Fundamentals of Programming and Computer Science. This notoriously rigorous introductory computer science course covered a wide variety of topics in Python, including object-oriented programming, recursion, data structures, algorithmic efficiency, and interactive graphics. For our term project, we were given just five days to design and develop an interactive application of our choosing that showcased what we had learned throughout the course.

I decided to create pyCraft, a two-dimensional sandbox game that combined aspects of two games I had grown up playing: Minecraft and Terraria. My goal was to implement many of the fundamental mechanics of Minecraft, such as mining, building, crafting, and world generation, while working within the two-dimensional environment of Terraria.

One of the more interesting parts of this project was developing the procedural terrain generation. I represented the world as a two-dimensional list of block objects, each with its own properties, such as toughness, color, and whether it could be mined. I developed algorithms to generate various layers of terrain, distribute different ores based on depth, and create underground cave systems. To make the caves look more natural, I initially generated random pockets of air underground and then performed several smoothing passes that determined whether a block should be solid or empty based on its surrounding blocks.

I also wanted the player to be able to continuously explore the world without being confined to the initially generated map. Rather than generating an unnecessarily large world at the start of the game, I implemented a system that would generate an additional 100 columns of terrain whenever the player approached either edge of the existing world. Additionally, I limited the rendered portion of the world to a 40-by-40 grid centered around the player.

Beyond world generation, I implemented player movement, gravity, collision detection, mining, block placement, and an interactive inventory system that allowed players to move, combine, and split stacks of items. I also developed a crafting system that used a dictionary to associate specific arrangements of materials within a crafting grid with their corresponding outputs.

Given that I had only five days to work on this project, I was extremely happy with how it turned out. While there were certainly areas that could have been improved upon, particularly the efficiency of generating new terrain, I was able to create a playable game that incorporated many of the concepts I had learned over the previous six weeks. This remains one of my favorite personal coding projects, both because of how much fun I had developing it and because of how much I was able to accomplish in such a short period of time.

If you are interested, feel free to check out my [source code on GitHub](https://github.com/LondonVision/15-112-Term-Project), where you can also find instructions on how to run and play the game.
