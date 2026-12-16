---
title: Mocktail Making Robot
date: 2026-12-15T15:30:31-06:00
# lastmod: 2026-12-15T15:30:31-06:00
# author: Author Name
# avatar: /img/author.jpg
# authorlink: https://author.site
cover: /pouring_gif.gif
# covercaption: a description of the cover image
# images:
#   - /img/cover.jpg
categories:
  - category1
tags:
  - tag1
  - tag2
nolastmod: true
# math: true
draft: true
summary: Franka arm pours a "mocktail" after user places an order
---

## Demo

{{< youtube z2Kwc_0eRWs >}}

## Project Overview

For the final project of ME 450: Embedded Systems in Robotics, our group enabled a Franka FER arm to pour a "mocktail" drink from a preset menu using computer vision. 

The system used one Intel RealSense camera and the ultralytics YOLO package to detect the bottles based on the color tape at the bottom of each bottle. After receiving a drink order from a service call, the Franka arm will pick up and pour the required bottles of juice based on the predetermined recipe. The Franka also has the additional feature to pick up a battery-powered mixer and mix the drink.

### Group Members

Karissa Barbu, Gina Jiang, Marika Ragnartz, Jeremiah Richard

