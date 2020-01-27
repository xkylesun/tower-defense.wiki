# Guardians - A variation of Tower Defense game


## Background

Guardians is an example of a tower defense game with a slight variation to play style. The basic rule of a tower defense game is that waves of minions will populate from the starting point and move toward the players’ base, player wins by defeating all minion or lose if minions enter the base. Players have a variety of towers to choose from and can place tower on the board at the associated costs.

In addition to the basic rules, Guardians made the following adaptations:
* Cost can only be generated with time at a constant rate. 
* Tower can only be placed on the minion’s path. Blocking the minion will stop the minions from moving forward, but will trigger minions to attack the blocking tower.
* Different waves may have different path toward the player’s base. Player may need to defend both path to win the game.


## Functionality & MVP

In Guardians, users will be able to:
* Start, pause, and reset the game board
* Place towers / defenders on the board

In addition, this project will include:
* A production README

## Wireframes

The game will only have a single page which has the game board rendered on the center; nav links to the Github and my LinkedIn are within the footer below the game board. Game control include start/pause game, reset game, and a lists of towers to drag and drop to the game board. All game controls are handled by mouse actions.

![](https://lh3.googleusercontent.com/OCxwjxKuSU6WFmdgvAszuM23eBsknyL5tNp0uchPLTV7Zh-dEpaV1-zRYm3QN-Bhcm2SHqwDDIurHXRYVGLjEfTaRn6cIHbVZmOI3m91RJQQnoYkbOGTW3enkwe4dJJ8Rq58SJO7QA2etugtlqeuDTBl-URd22M4LR19w2iWN33XU3GOE1DWLXAWAaFgqu3u1eV5vIEfEwiF35GhpvyXYa0p8d21MsVWKtmIHNoivSrsWeQQ4ISgxU-G-sf1kgBXTh6nTXYJmvc4_ibK6aDrQYnqknhU0_MVjvn8P4YPNP14FasTZBgshiecqf2YEIpNBrrKdf5mRqoxTwpeOn3yyhf3P8f0V3lCQrLCZe6A9vY4c36FDtYZXBjxDy5OGkGADAd6gghDmWWMS1PdNWFbaZE14oiAjV8edIG_FoKnmZN2kkJntdwJXurDZRdCM0pFimRFy_0muGTtHDioHReZJAkyLM9yC4cRQ_D5PB7sqewTyCkMK0ew8fkxDJCh5X7HUkYCPhk4TDzKO1ZUWZ3Qnn0hc87jgZmnsB61PyHxVM8809___RoNfeJE76hYgdOrsEiCBCGSoPLaDIPflznO7B4R-y1kSUzTTmLUp_Ua0ISnn69cZyptrZoFmwoq3giy8SnFnhXD_IKhksNnIuq3YmBJDDYpYmikPqSRU_yVy9LQch-w1q1U6w=w679-h555-no)


## Architecture and Technologies

This project will be implemented with the following technologies:
JavaScript for game logic,
Canvas for game rendering

In addition to the entry file, there will be three scripts involved in this project:

* board.js: this script will define the grid that resembles the game board.  It will also handle rendering logic and requestAnimationFrame for printing board on the html page. 
* minions.js: this script will define the minion class and its move/attack logic. 
* tower.js: this script will define the tower class and its attack logic.
* game.js: this script handles game logic including generating cost, place tower, minion population, and game status.


## Implementation Timeline

Day 1: Setup all necessary Node modules, including running and render a 10 * 8 grid on the main page that resembles game board.

Day 2 & Day 3: 
Complete the constructor and functions for game components (minions, towers, game). Also, complete the move and attack logic for minions.

Day 4: Install the controls for the user to interact with the game. Implement validation logic for invalid movements. 

Day 5: Style the front-end with CSS, and bug fixes.


## Bonus features

There are many ways how this game can be improved. 
Stylistically, minions and towers can be rendered with sprite images and may includes animation for attack and move action.
Player will have a cap on the total amount of towers on the board. 
Player can remove towers from the board and received a discounted cost.

