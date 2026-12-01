# Bike Traveler

The concept of the game is that you ride a bicycle and have 30 seconds on the clock. You have to stay alive until the 30 seconds run out without hitting any obstacles. After that, the game calculates your distance and speed based on how fast you pedaled. There are buttons you press to move left and right so you can dodge the obstacles. Whoever gets the highest score—based on speed and distance—makes it onto the top 5 leaderboard.


## Setup the project
open terminal and type this command
`Main Project`
```bash
git clone https://github.com/jeremiskie/bike-traveler.git
```
and
`Secondary Project`
```bash
git clone https://github.com/jeremiskie/bike-traveler-is.git
```

open both project `Main Project` and `Secondary Project` then open terminal
type this `cmd`
```bash
npm install
```


## Run Program
first thing to open the project is the main project.
to run these project, you need to run this `cmd`
`Main Project`
```bash
npm run dev
```
it will display the `http://localhost:3000`.
if you see that url port you can open any browser, but don't yet start because you need
to run the second project.

next open another window of your ide for your `Second Project` then

same approach type this `cmd`
`Second Project`
```bash
npm run dev
```
then you will see this url `http://localhost:3001`, notice there is 1 at the last 4 digit number
because the system will automatically add "1" if there is another project currently running background


## Project Structure

```text
├── app/
│   ├── leaderboards/
│   │   └── page.ts              # Leaderboards display & save user records (highest speed and high distance)
│   └── page.ts                  # Initializes and renders the game
├── components/
│   ├── game/                    # Modular game components ("Lego" pieces)
│   │   ├── GameCharacter.ts
│   │   ├── GameHeader.ts
│   │   ├── GameObstacle.ts
│   │   ├── GameOverDialog.ts
│   │   ├── GameRoad.ts
│   │   ├── GameScene.ts
│   │   └── GameSetupDialog.ts
│   └── ui/                      # Pre-built shadcn/ui components
├── constants/
│   └── game.ts                  # Character speed, animation, and velocity settings
├── hooks/                       # Game logic and state/data hooks
│   ├── useGameAnimation.ts
│   ├── useGameLoop.ts
│   └── usePlayControls.ts
├── lib/
├── public/
├── types/
│   └── game.ts                  # Object types and data type definitions
└── utils/
```


## Flow of the game
The port of `localhost:3001` should be open first because you need to put your height by ft (e.g 5'8), then after it calculates your height 
it will show your correct seatpost cm and mm size to adjust your seat and make it comfortable, also for your feet to reach the pedals, then 
you may start the game.

While you in main game `localhost:3000` the first show up or landing page is it requires to put your code name 3 digit code name then 
click start, while playing you have 30s and need to dodge the obstacles until the time is finish and you need to pedal as much as you can
to increase your speed and increase your long distance then your record will be saved at top 5 leaderboards.

you will redirectly you backto 3001 to see your avg speed and long distance then it will compare it to the fastest land animal 
in the world and you can still play again.

If you failed to dodge the obstacles and die it will redirectly back to you in 3001 port and you will see your avg speed and distance 
then it will compare to fastest land speed animal then you can play again, also it will saved your record in the leaderboards.
