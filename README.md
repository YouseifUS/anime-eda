# What Makes an Anime Successful?

An exploratory data analysis of 14,478 anime from MyAnimeList, using Python.

## Key findings

1. **A score of 7 is good.** Only 27.9% of anime reach it.
2. **Popular anime tend to score higher** (Spearman = 0.74), but this does not prove causation.
3. **The manga advantage is mostly linked to popularity.** The gap between manga adaptations and original anime dropped from 1.07 to 0.29 points among anime with at least 1,000 votes.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy

## How to run

1. Download `AnimeList.csv` from [Kaggle](https://www.kaggle.com/datasets/azathoth42/myanimelist).
2. Put it in the same folder as `anime_eda.ipynb`.
3. Run `pip install jupyterlab numpy pandas matplotlib seaborn scipy`.
4. Open the notebook and run all cells.

## Limitations

- The data is from 2018.
- About 29% of anime have an unknown source, and 41% have no studio listed.

## Note

This is a learning project, built with guidance from an AI assistant.
