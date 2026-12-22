---
layout: project
title: Crochet Instruction Maker
description: Personal programming project using computer vision
technologies: [Python, OpenCV, Computer Vision, Image Processing]
image: /assets/images/crochet-cover.jpg
---

In 2023, I had a few friends who enjoyed crocheting and would often work on projects based on images made up of grids of different colors. One thing I noticed was that they spent a lot of time manually counting how many stitches of each color they needed to make before switching to the next color. I thought this was something I could automate, so I decided to write a Python program that would turn these images into a set of easy-to-follow crochet instructions.

To begin, I used OpenCV to detect the horizontal and vertical grid lines within an image. From these lines, I calculated the midpoint of each square and used the surrounding pixels to determine its color. I then compared the RGB values of each square to a predefined list of colors to determine which color it most closely resembled.

Now that I had a two-dimensional representation of the image, I could go through each row and count the number of consecutive stitches of each color. I also accounted for the alternating direction in which each row is crocheted by reversing the instructions for every other row. The program ultimately produced two outputs: a text file containing the row-by-row instructions and a version of the original image annotated with the number of consecutive stitches of each color.

While the program works best with clearly defined grids and a relatively small number of distinct colors, I was happy with how it turned out. I spent about a week working on this project in my free time, taking my time and enjoying the process. It was a fun opportunity to explore computer vision while making a few of my friends' lives a little easier.
