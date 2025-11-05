# Video Game Sales Market Analysis

## Overview
This project examines historical video game sales across different platforms, genres and regions.  
The analysis aims to identify which platforms and genres perform best, how sales evolve over time, and whether ratings are associated with higher sales.

## Dataset
The dataset typically includes:

- Game title, platform and release year
- Genre
- Sales by region (e.g. North America, Europe, Japan, Others)
- Critic and user scores (depending on the dataset version)

> Note: Raw data is not included in this repository.  
> The notebook assumes CSV files stored in a `data/` folder.

## Tech stack
- Python: `pandas`, `numpy`
- Visualization: `matplotlib`, `seaborn`
- Statistics: `scipy.stats` (for hypothesis testing)
- Environment: Jupyter Notebook

## Key questions
1. Which platforms and genres generate the highest sales overall?
2. How do sales trends change over time?
3. Are better-rated games (critic/user scores) associated with higher sales?

## Methodology
1. Clean and preprocess the data (missing values, inconsistent labels).
2. Analyze sales distribution by platform, genre and region.
3. Explore time trends (e.g. sales by year).
4. Perform hypothesis testing to evaluate relationships between scores and sales.

## Example insights
- Certain console generations show clear peaks in sales, followed by declines as new hardware is introduced.
- A few genres dominate global sales, while others perform well only in specific regions.
- Ratings may correlate with sales for some segments, but not uniformly across all platforms or genres.

## How to run
1. Clone this repository.
2. Place the CSV files into a `data/` folder.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
