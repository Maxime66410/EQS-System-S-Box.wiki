# How the EQS Works

Every query goes through four steps.

![Random path query](https://raw.githubusercontent.com/Maxime66410/EQS-System-S-Box/main/.github/assets/Screenshot02.jpg)

## 1. Generate

Points are placed on a grid around the agent. The grid spacing is `Step` and only points within `Radius` of the agent are kept.

* With `bUse2D` on, the grid is flat and the points form a circle at the height of the agent.
* With `bUse2D` off, the grid is in three dimensions and the points form a sphere.

A smaller `Step` gives more points and more precise results, but every point costs time to score. In 3D the number of points grows very fast.

## 2. Score

Each point is checked by every test in the `Tests` list. Each test gives the point a score, and each test has a `Weight` and a `Priority`.

The score of a point is a weighted average:

```
score = sum(test score × Weight × Priority) / sum(Weight × Priority)
```

So a test with a higher weight or priority counts more in the final score.

## 3. Normalize and filter

All scores are divided by the best score of the query, so the best point always ends up at 1.

Points with a score of 0.1 or less are removed.

## 4. Pick and move

The system keeps the points that:

* have a score of at least `minScoreThreshold`
* get a score above 0 from every test that has the highest priority

If no point passes both checks, all the remaining points are used instead.

Then one point is picked at random, but better points are more likely to be picked. This keeps agents from always going to the exact same spot.

The agent then walks there with its `NavMeshAgent`, and the result is saved in the cache. See `GetCachedResults()` in [[API Reference]].
