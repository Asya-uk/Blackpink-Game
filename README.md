#  Traveller game — Java Platformer Game
 
A simple 2D platformer game built in Java using the City Engine (cs2d) library. Jump across platforms, collect candies, avoid obstacles, and grab the crown to win!
 
---
 
##  Gameplay
 
- Run and jump across platforms to collect all the candies
- Avoid bombs (obstacles) — touching one resets the level
- Each level has a unique candy design
- **Level 3:** Ride moving platforms and grab the **crown** on the final platform to win the game
---
 
##  Controls
 
| Key | Action |
|-----|--------|
| `←` / `→` | Move left / right |
| `Space` | Jump |
 
---
 
## Project Structure
 
```
src/
└── game/
    ├── Game.java            # Entry point, manages level transitions
    ├── GameLevel.java       # Abstract base class for all levels
    ├── Level1.java          # Level 1 — static platforms, basic candies
    ├── Level2.java          # Level 2 — new layout, obstacles added
    ├── Level3.java          # Level 3 — moving platforms, crown to win
    ├── Player.java          # Player character and movement
    ├── Candy.java           # Collectible candy (image changes per level)
    ├── CandyPickup.java     # Collision listener for candy collection
    ├── Crown.java           # Final collectible — triggers game win
    ├── CrownPickup.java     # Collision listener for crown collection
    ├── Obstacle.java        # Bomb/obstacle object
    └── MovingPlatform.java  # Platform that moves left and right
data/
    ├── candy1.png           # Candy image for level 1
    ├── candy2.png           # Candy image for level 2
    ├── candy3.png           # Candy image for level 3
    ├── crown.png            # Crown image
    ├── ground.png           # Ground texture
    ├── platform.png         # Platform texture (level 1 & 3)
    ├── platform2.jpg        # Ground texture for level 2
    └── platform2b.jpg       # Platform texture for level 2
```
 
---
 
##  How to Run
 
### Requirements
- Java JDK 8 or higher
- City Engine library (`city.cs.engine`)
- IntelliJ IDEA (recommended) or any Java IDE
### Steps
 
1. Clone the repository:
```bash
   git clone https://github.com/your-username/candy-collector.git
```
 
2. Open the project in IntelliJ IDEA
3. Make sure the City Engine `.jar` is added to your project dependencies:
   `File → Project Structure → Libraries → Add JAR`
4. Run `Game.java` as the main class
---
 
##  Levels Overview
 
| Level | Platforms | Special Feature |
|-------|-----------|-----------------|
| 1 | 6 static | 4 candies to collect |
| 2 | 6 static | Obstacles (bombs) added |
| 3 | 3 static + 3 moving | Moving platforms + Crown to win |
 
---
 
##  Easy Customisation
 
| What | Where |
|------|-------|
| Candy image per level | `Candy.java` → `levelImages[]` array |
| Platform speed | `Level3.java` → `MovingPlatform` constructor, last parameter |
| Platform movement range | `Level3.java` → `leftLimit` and `rightLimit` parameters |
| Number of candies required | `GameLevel.isComplete()` |
| Player starting position | Each `LevelX.java` → `player.setPosition(...)` |
 
---
 
## 🛠️ Built With
 
- [Java](https://www.java.com/)
- [City Engine (cs2d)](https://www.city.ac.uk/) — 2D physics game engine
- [JBox2D](https://github.com/jbox2d/jbox2d) — physics engine (bundled with City Engine)
