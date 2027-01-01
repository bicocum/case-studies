# Günebakan: pick your room by its light

A hotel booking concept. Guests move through a day, see when the sun reaches each terrace, and choose their room by its light.

**[Open the prototype](https://bicocum.github.io/case-studies/hotel/)**

[![The hotel in the morning, with yellow markers on the rooms in the sun](images/hotel-morning.jpg)](https://bicocum.github.io/case-studies/hotel/)

- **Type:** concept prototype for an invented hotel
- **Works on:** desktop and phone

## Problem

Hotel sites describe rooms by size and view. They rarely say when the sun reaches the terrace, although it decides whether breakfast outside is pleasant or the afternoon is too hot.

## The idea

Make light the way to choose a room.

- **Play the day.** The sun moves and the shadows follow. Yellow markers show which terraces are in the sun.
- **Start from a habit.** Guests can ask for sun at breakfast, sun until evening or shade after lunch.
- **See it for your dates.** Sun times change with the month of the stay.
- **Book from there.** The room, dates and summary stay next to the view.

![The same hotel just after sunrise, with lights on in the rooms](images/hotel-sunrise.jpg)

## Design decisions

- **The hotel is the menu.** Rooms are chosen on the building, so their position and level are clear.
- **There is also a list.** It shows the same sun times for every room, for people who prefer to compare or use a keyboard.
- **One yellow.** It marks sunlight and the main action.
- **The sun times are calculated.** They come from the sun's path and the shade in the 3D model, including walls, trees and the hill.

## How it was made

Built with Claude Code, using the steps from my prototype skill and the rules from my website skill. [Hallmark](https://github.com/Nutlope/hallmark) and [Emil Kowalski's skills](https://github.com/emilkowalski/skills) guided the visual and motion details. The 3D scene uses [Three.js](https://threejs.org).

The hotel, rooms and prices are invented, and no booking is made.
