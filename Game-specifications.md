# Game

## Golbal

- 2D game - objects motions are only in X/Y axes -
- Single player game
- Browser game - maybe mobile later -
- The screen size is fixed - but the implementation will allow responsiveness for the future -
- You - the user - can create an account at the end of the first game if you want to save your scores

## Rules

- You are an astronaut and you start in the middle of the screen
- You have only 3 lives
- Spaces objects - planets, ships, asteroids, etc... - are coming from outside of the screen (in all directions)
- You have to sidestep all this object by moving - in X/Y directions -
- If you collide with an object, you lose a life. If you have no more life, you lose and it's the end of the game.
- The score is determined by the number of seconds of play + the points owned by colliding some objects that are bonuses.
- There are multiple bonuses objects available, each worth a certain amount of points. Bonuses objects have the same motion types that classical space objects.
- There are different levels in the game, each level increase the complexity of the game - objects move quickly, bonuses spawn less frequently, etc.. - and a package of new designs - new backgrounds, new objects skins, etc.. -
- You will level up - to the level N+1 - when you reach a certain amount of points. If you collide a lot of bonuses you pass to the N+1 level quickly...