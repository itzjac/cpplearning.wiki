We prompted Claude 3.5 Sonnet (free version) to create a complete game experience in 2026 by creating classic video game clones.

Introducing  Ms. Claudia (a Ms. Pac-Man clone), and yes the model was cute-capable enough to include the red hairbow. I know, we demand the red lipstick too, might get that one in a future upgrade.


<p align="center">
<img width="113" height="101" alt="image" src="https://github.com/user-attachments/assets/979b88d5-1f40-44e9-8173-d3e7b5800d4a" />
<img width="283" height="252" alt="556485058-7381379c-1a92-48e3-b22c-730925412df3" src="https://github.com/user-attachments/assets/e6bfd0f1-79a7-4cca-a9d9-999332c20ad6" align="center"/>
</p>

After 1hr of prompting, it was capable of producing a fully functional prototype with a fixed maze,
score, infinite level progression, game over conditions.

<p align="center">
<img width="667" height="799" alt="556374596-88a9981e-3566-44b5-b860-ca03d4868a2c" src="https://github.com/user-attachments/assets/3696c5e7-0f13-4bf5-8ec8-de5a9f8680a2" />
</p>

Changes like switching to a fixed camera to vertical scrolling were a complete success.
While other changes like replacing hard coded maze to a binary file took us to a never ending loop of fixes,
the model kept breaking and repeating mistakes with every new prompt.

The most challenging part for the model was to actually create compelling in-game AI.
Even describing at the very detailed level the behavior of each of the ghosts: Blinky, Pinky, Inky and Clyde. 
It kept breaking other stuff, ghosts' navigation, respawning. To a point that it became clear it was easier to start coding it properly than 
spending more prompt time.

<p align="center">
<img width="423" height="427" alt="image" src="https://github.com/user-attachments/assets/6b762da5-c942-4057-965a-4a645395e9a0" />
</p>


Do you want to know more about game development with AI-driven tools? We
opened a dedicated repo for future game clones, portability and improvements [AI-driven](https://github.com/itzjac/aidriven).

PLAY Ms. Claudia "no red lipstick edition" [v1.0 release](https://github.com/itzjac/aidriven/releases/tag/v1.0) or
keep track of updates, nerd stats, code and more details [here](https://github.com/itzjac/aidriven/blob/main/Games/MsClaudia/README.md).


