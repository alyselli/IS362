# Final Project Presentation: What Makes a Video Game Successful?

**IS 362 — Speaking guide (approximately 3–4 minutes)**

## Introduction — show the top of the notebook

Hi everyone. For my final project, I wanted to look at what makes a video game successful. I chose this topic because I enjoy gaming, and I was curious about whether games with better reviews actually tend to sell more copies.

I focused on three things: critic and user ratings, genre, and gaming platforms. I used global sales as my measure of commercial success. In this dataset, sales are measured in millions of copies, rather than dollars.

## Data and challenges — show the cleaning section and rating coverage chart

I used two different data sources. The first was a video game sales and ratings dataset from Kaggle, with almost 17,000 records. The second was a web table from Wikipedia that contains information about console hardware sales.

One challenge was that the user score column contained values labeled "TBD," meaning that the score wasn't available yet. I couldn't treat those as a score of zero, so I converted them into missing values. I also multiplied the user scores by ten so that they would be on the same scale as the critic scores.

Another challenge was that the two sources used different names for platforms. For example, the sales dataset used PS2, but the web table used PlayStation 2. I created a mapping that standardized these names so that the two datasets could be joined using the platform.

As you can see from the rating coverage chart, a lot of the ratings were missing. I kept the unrated games when looking at genre and platform sales, but used only games with both scores for the ratings comparison.

## Results — show the ratings chart and genre chart

For my statistical analysis, I used Spearman's rank correlation to see whether higher scores tend to correspond with higher sales. The critic score correlation was about 0.38, compared with about 0.16 for the user score. Both were positive, but the relationship was stronger for critic scores.

The chart makes this easier to see. Games with critic scores between 90 and 100 had median global sales of about 1.56 million copies, compared with about 130,000 copies for games with critic scores below 50.

I also grouped games by genre and ranked them by their median sales. The Platform genre, meaning platformer games, ranked first at about 275,000 copies per game release, followed by shooters and sports games.

I thought this was interesting because when you use total sales instead of median sales, action games had the highest total. This shows why the type of measurement you choose can affect the conclusion.

## Console results and conclusion — show the scatterplot

Finally, I compared console hardware sales with median sales per recorded game release. The relationship was fairly weak, with a correlation of about 0.16 across 19 consoles. This suggests that a console selling more hardware doesn't necessarily mean that the typical recorded game on that console also sold more copies.

One limitation is that the game data goes through 2016, while my console source reflects lifetime hardware sales from a later snapshot. Some games were also missing ratings, so I wouldn't generalize these findings to every game or the current gaming industry.

Overall, I found that critic ratings were more closely related to sales than user ratings, and that genre also mattered when comparing typical sales. However, ratings alone don't explain why a game becomes successful.

Thank you!

---

## Quick rehearsal notes (not part of the spoken script)

- **Correlation:** how two variables tend to move together; it does not tell us which caused the other.
- **Spearman:** uses the order or ranks of values, which is useful when sales are very skewed.
- **Median:** the middle value, less affected by unusually popular games than the average.
- **groupby:** splits records into groups before calculating a statistic.
- **merge:** combines the game and console data on matching platform codes.
- **p-value:** how surprising the observed association is under the null hypothesis and test assumptions; both score correlations had very small exploratory p-values, the console correlation did not.
- **New feature:** ranking genres with pandas rank(), plus Spearman rank correlation. Confirm which one was not covered in class.
- Practice navigating the notebook in the order above. Speak in your own words and make sure you can explain the code before presenting.
