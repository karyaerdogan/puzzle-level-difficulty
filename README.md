
# Candy Crush Saga: level difficulty in one episode

A look at one 15-level episode of Candy Crush Saga from a level designer's point of view: how hard each level is, where players get stuck and whether the difficulty curve gives players a break after hard levels.

![Win rate per level](analysis/difficulty_curve.png)

## Key findings

- Levels 8 and 15 are the hardest. Only about 4 in 100 attempts win and most players who reach them (67% and 62%) don't pass them during the week.
- Levels 7 to 12 form a long hard stretch. After level 6, players don't get a really easy level again until level 13.
- After that stretch, level 13 is easy and level 14 is moderate before the big jump into level 15. This may be a deliberate build-up that lets players feel ready for the final level.
- The biggest jump is into level 15, which needs about 7 times more attempts per win than level 14.
- Levels 8 and 15 alone make up about 41% of the attempts needed to clear the episode.
- Level 8 is the one I would test first. It is as hard per attempt as the final level but it sits in the middle of the episode with no easy level after it and players give up on it sooner.

The full analysis, including data checks, methods and limitations, is in the [notebook](analysis/candy_crush_level_difficulty.ipynb).

## Data

One week of play (1–7 January 2014) from 6,814 players, collected by King and loaded from [OpenML (dataset 43471)](https://www.openml.org/d/43471). Each row is one player, on one day, on one level, with their number of attempts and wins.

## Run it

```
pip install -r requirements.txt
jupyter notebook analysis/candy_crush_level_difficulty.ipynb
```