# rock-paper-scissors-war
There are a total of thirty items: ten scissors, ten rocks, and ten papers. When scissors collide with rocks, they will turn into rocks, and so on. However, it's not that simple. A black hole has appeared!!! It can appear anywhere at any time, and any item that touches the black hole will randomly transform into one of the three types. The last thirty unified items in the world will become the ruler! Will you take the bet?

## How to play
- Pick a side. Green frames are your allies, red frames are the type that beats you.
- Win by converting everything, or by having the most items when the 60-second timer ends. Losing every ally ends the run.
- Click or tap the battlefield to cast the selected skill (keys 1, 2, 3 on desktop). Skills cost energy, which refills over time.
  - Shockwave: pushes everything in range away.
  - Freeze: stops opponents in range; they cannot convert others but can still be converted.
  - Shield: allies in range cannot be converted, and convert the attackers that touch them.
- Black holes appear from level 2.
- From level 2, attackers launch raids: allies inside the red circle switch sides when it closes. Shields do not stop this, so push allies out with a shockwave.
- Each cleared level lets you choose one of three upgrades, and the next level is harder. The leaderboard score is the number of levels cleared.

## Leaderboard security
`database.rules.json` holds the Firebase Realtime Database rules. Changing the file does not deploy it: paste it into the Firebase console (Realtime Database > Rules) and publish. It needs the Anonymous sign-in provider enabled. Keep the limits in sync with `MAX_NAME_LENGTH`, `MAX_SCORE` and `MIN_LEVEL_TIME` in `index.html`.
