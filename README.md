Project 4 - Memory Matching Game

Submitted by: Eduardo M. Sanchez-Pereyra

Memory Matching Game is a SwiftUI card game app where users flip over cards to find matching pairs. When two matching cards are found, they disappear from the board. Users can reset the game at any time and select how many pairs they want to play with.

Time spent: 6–8 hours spent in total

Required Features

The following required functionality is completed:

 App loads to display a grid of cards initially placed face-down:

Upon launching the app, a grid of cards is visible.

Cards are facedown to indicate the start of the game.

 Users can tap cards to toggle their display between the back and the face:

Tapping on a facedown card flips it to reveal the front.

Tapping a second card that is not identical flips both back down after a short delay.

 When two matching cards are found, they both disappear from view:

The app checks if two selected cards match.

If they match, both cards disappear from the grid.

If they don't match, they return to the facedown position.

 User can reset the game and start a new game via a button:

A "New Game" button allows users to reset the game.

The button reshuffles the cards and resets all game state.

Optional Features

The following optional features are implemented:

 User can select number of pairs to play with (2, 4, or 8 pairs).

Implemented using a Picker with segmented control style.

Changing the number of pairs automatically starts a new shuffled game.

 App allows for user to scroll to see pairs out of view.

Implemented using a ScrollView wrapping the LazyVGrid.

 Added visual improvements and animations:

Styled cards with rounded corners and colored borders.

Smooth flip animations when cards are tapped.

Custom color theme for cards and buttons.

Additional Features

The following additional features are implemented:

Prevents users from selecting more than two cards at once.

Cards are randomized every time a new game starts.

Smooth delay animation when checking for matches.

Uses SF Symbols for dynamic and scalable card designs.

Video Walkthrough

Here's a walkthrough of implemented user stories:

https://www.loom.com/share/b584ae91e40f4a90bbf6cc5b83565ce7




Notes

One challenge encountered during development was managing the card matching logic while preventing users from selecting more than two cards at a time. Implementing a temporary lock (isCheckingPair) helped prevent unintended interactions during the matching delay.

Another challenge was ensuring matched cards disappeared while maintaining proper grid spacing. This was resolved by conditionally hiding matched cards while keeping layout alignment consistent.

License
Copyright 2026 Eduardo M. Sanchez-Pereyra

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
