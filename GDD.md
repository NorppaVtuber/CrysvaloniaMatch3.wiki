Crysvalonia Match-3 Game Design Document

Description

A match-3 puzzle game made for the art roleplaying group Crysvalonia. In it, the player will make matches of three or more pieces for as long as they have moves left. Once they run out of moves, the game will grade their score from D to S and depending on the score the player will be rewarded items in the roleplaying side of Crysvalonia. This will need to be done manually on Crysvalonia’s website, as Lorekeeper doesn’t support this kind of game.

Philosophy of design

Since the game is made as a fun little side activity for members of the Crysvalonia group, naturally that will be the theme as well. All art will be the same as what is used in the site’s item shops (this is done to save up some time and ensure higher quality for both)

The reasons for development

Obviously, this game is part of my thesis so that’s a big reason for developing Crysvalonia Match-3. However, another reason is the fact that I want to practise my coding skills and force myself to problem solve without help. And the third reason is the fact that I’m also making a ton of new art assets for Crysvalonia’s website, and they reminded me of a match-3 puzzle game so much I couldn’t stop the inspiration.

Key Ideas

-	The ability for players to earn extra site items and currency
-	Something to set us apart from other arpg groups
-	Match-3 puzzle games are super fun

Objective

Objective of the game is to get as much score as possible with the limited amount of moves the player will have. The higher the score, the better items the player can get.

Rules

The rules are the standard rules most match-3 games use. Make a match of three identical pieces either horizontally or vertically and they get destroyed, giving you points. Try to get as many points as you can before you run out of moves.

There most likely is no need for a tutorial since almost everyone knows how to play these kinds of games.

Gameplay

The gameplay loop is simple and unchanging. I might add more features in the future, but for this thesis part of the project my goal is to make a simple game. The difficulty can be adjusted by having more/less moves.

Objects

Game master character who runs the game within the world of Crysvalonia will be created. On top of that all kinds of simple 2D art assets are needed to make the UI, the game pieces etc.

Feature list

MVP: 
-	Ability to make matches of three
-	Animations to make the pieces move smoothly on the board
-	Some kind of particle effect when the pieces get destroyed.
-	WebGL build
-	Ability to collect points and get a grade based on the amount of points collected -> will determine the rpg item the player will get
-	Easy, medium and hard difficulty

If there’s time:
-	Power ups (bomb for making a T or L shaped match, rocket for making a match of 4 and some kind of magic bag for making a match of 5)
-	More particle effects for moving the pieces around
-	Time trial mode where instead of having a set amount of moves there will be a set amount of time
If there’s even more time/Plans for the future:
-	Steal more ideas from other match-3 games