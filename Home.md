**Welcome to the Bully-Balls wiki!**

Welcome to Bully Balls, a fun and challenging Pygame-based game where you control a cement generator to fill an area while dodging bouncing balls. Survive 8 rounds, use power-ups strategically, and aim to complete exciting challenges!

**Overview**

In "Bully Balls," you navigate a generator that lays cement to fill 90% of a 600x600 play area. Each round introduces more bouncing balls that threaten your lives. With 3 lives to start, power-ups available from round 6, and a variety of challenges to conquer, the game tests your reflexes and strategy.
Features

    Dynamic Gameplay: 8 rounds with increasing difficulty as more balls are added.
    Power-Ups: Unlock "Pause," "Slow," and "Remove" power-ups after round 5 to aid your survival.
    Challenges: Three timed challenges to test your skills ("The Man," "The Myth," "The Legend").
    Responsive UI: Clean menus, including Main Menu, Instructions, Challenges, and Game Over screens.
    Immunity System: Temporary invincibility after respawning, indicated by a green bubble.

**Installation**

        Python 3.x installed ([Download Python](https://www.python.org/downloads/))
        Pygame library

    Objective: Fill 90% of the play area with cement across 8 rounds.
    Lives: Start with 3 lives. Lose a life if a ball hits you, and respawn with a 3-second countdown and 2-second immunity.
    Rounds: Each round increases the number of balls (e.g., 2 balls in round 1, 9 in round 8).
    Power-Ups: From round 6, choose one power-up per game:
        Pause: Stops balls for 5 seconds.
        Slow: Halves ball speed for 5 seconds.
        Remove: Eliminates one ball permanently.
    Completion: Finish all 8 rounds to win, with special challenge recognition if conditions are met.

**Challenges**

Test your mastery with these optional goals (viewable in the "Challenges" menu):

    The Man: Complete the game in under 4:45 minutes.
    The Myth: Complete the game in under 4:45 minutes without dying.
    The Legend: Complete the game in under 4:15 minutes without dying or using power-ups.

Upon completion, a special "Challenge Completed" menu will display if you meet any of these criteria.
Controls

    Movement:
        W: Move up
        A: Move left
        S: Move down
        D: Move right
        E: Activate selected power-up (available from round 6, one use per game).
        ESC: Pause the game.
    Menus: Click buttons with the mouse to navigate.

**Contributing**

Feel free to fork this repository and submit pull requests with improvements! Ideas for enhancements:

    Add sound effects and music.
    Implement a high-score system.
    Introduce new power-ups or ball behaviors.

Please follow these steps:

    Fork the repo.
    Create a new branch (git checkout -b feature-name).
    Commit your changes (git commit -m "Add feature").
    Push to the branch (git push origin feature-name).
    Open a pull request.

**Credits**

    Developed by: Chethan Srihari A
    Framework: Built with Pygame.