# What's on the Menu? Predicting a Recipe's Course from Its Ingredients and Nutrition

**By:** Cindy Chen and Leah Goldberger

---

## Introduction

Every recipe online makes a promise: follow these steps and you'll end up with a great dinner, dessert, or drink. But which kinds of recipes actually deliver, at least in the eyes of the people who make them? And is there something about a recipe's ingredients and nutrition that gives away what kind of dish it is?

To explore this, we use a dataset of recipes and reviews from [food.com](https://www.food.com), a recipe-sharing site where users post recipes and rate other users' recipes from 1 to 5 stars. The data covers recipes and reviews posted since 2008 and comes in two parts: a table of **83,782 recipes** and a table of **731,927 reviews**. After merging them, there are **234,429 rows**, one per recipe–review pair, which we use to compute each recipe's average rating.

**Our central question: What kinds of recipes tend to get higher ratings?** In particular, we look at whether recipes tagged "healthy" are rated differently from other recipes. In the second half of the project, we build a model that predicts what kind of dish a recipe is (main dish, dessert, side dish, appetizer, or beverage) from its nutrition and ingredients.

This matters to anyone who cooks, and to sites like food.com, which rank and recommend recipes based on ratings and organize them by course. If certain kinds of recipes are systematically rated lower, or if a recipe's course can be predicted automatically, that affects which recipes people find and try.

The columns most relevant to our question are:

| Column | Description |
|---|---|
| `name` | Recipe name |
| `id` | Recipe ID |
| `minutes` | Minutes to prepare the recipe |
| `submitted` | Date the recipe was submitted |
| `tags` | Food.com tags for the recipe (e.g. "healthy", "desserts", "main-dish") |
| `nutrition` | Calories, total fat, sugar, sodium, protein, saturated fat, and carbohydrates (all but calories in % daily value) |
| `n_steps` | Number of steps in the recipe |
| `ingredients` | List of the recipe's ingredients |
| `n_ingredients` | Number of ingredients in the recipe |
| `rating` | A single user's rating of a recipe, from 1 to 5 stars |
| `avg_rating` | The average rating of a recipe across all of its reviews |

---

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

**1. Merging recipes with their ratings.** We began by left-merging the recipes with the reviews on recipe ID so every recipe is kept (even if no one reviewed it). We then computed each recipe’s average rating and added it back to the recipe’s table as `avg_rating`, so that the final dataset has one row per recipe.

**2. Treating ratings of 0 as missing.** Food.com rates recipes from 1 to 5 stars, so a rating of 0 is not actually a real score. The zero rating appears whenever a user writes a review without choosing any stars; for instance, one such review reads, *"Just an observation, so I will not rate."* Keeping these 0s would unfairly pull certain recipes' averages down, so we replaced them with `NaN` before computing averages. Afterwards, 2,609 recipes have no average rating because none of their reviews included stars.

**3. Splitting the nutrition column.** The `nutrition` column stores seven values in a single piece of text, like `"[138.4, 10.0, 50.0, 3.0, 3.0, 19.0, 6.0]"`. We split it into seven numeric columns: `calories`, `total_fat`, `sugar`, `sodium`, `protein`, `saturated_fat`, and `carbohydrates`. Some values are very large (one recipe lists 45,609 calories!); these are most likely whole-batch recipes, like a full cake or a big pot of soup, rather than errors, so we kept them.

**4. Converting list-like text and dates.** The `tags`, `ingredients`, and `steps` columns are stored as text that looks like a list, so we converted them into real lists that can be searched and counted. We also converted `submitted` into a date.

**5. Removing unrealistic cooking times.** Authors type in cooking times themselves, and some aren't realistic. In our exploratory analysis, we found that some recipes list 0 minutes, and one lists 1,051,200 minutes (about two years). We set the 67 cooking times of 0 minutes or over one week to `NaN`. This keeps long but legitimate recipes while keeping extreme typos from distorting averages and plots.

**6. Creating a course column.** For our prediction problem, we created a `course` column from each recipe's tags: main dish, dessert, side dish, appetizer, or beverage. Many recipes have several course tags or none, so we assigned a course only to recipes with exactly one of these five tags (54,133 recipes). The rest have a missing `course`. Here are the first few rows of the cleaned data (selected columns):

| name | minutes | n_ingredients | avg_rating | calories | sugar | protein | course |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 brownies in the world best ever | 40 | 9 | 4 | 138.4 | 50 | 3 | desserts |
| 1 in canada chocolate chip cookies | 45 | 11 | 5 | 595.1 | 211 | 13 | NaN |
| 412 broccoli casserole | 40 | 9 | 5 | 194.8 | 6 | 22 | side-dishes |
| millionaire pound cake | 120 | 7 | 5 | 878.3 | 326 | 20 | desserts |
| 2000 meatloaf | 90 | 13 | 5 | 267 | 12 | 29 | main-dish |

### Univariate Analysis

<iframe
  src="assets/cooking-time-hist.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Here, we find that cooking time is heavily right-skewed. Most recipes take under an hour, with the most common times being around 20-40 minutes, and only a small number take several hours. We also opted to show only recipes up to 3 hours, which covers about 93% of recipes. This is because a small number of legitimate recipes (like marinated dishes) may take many hours, and including them would stretch the x-axis so much that the 20-40 minute range would be squished into a few bars. The longer recipes are still kept in the data, but they are not shown here.

Average ratings were also found to be very lopsided. About 57% of rated recipes have a perfect 5-star average, with an overall mean of 4.63. Because ratings appear to be very inflated, and are bunched up near 5, even small differences between groups of recipes can be meaningful.

### Bivariate Analysis

<iframe
  src="assets/sugar-by-course.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

As expected, desserts have by far the most sugar (a whopping median of 94% of daily value!), followed by beverages, while main dishes, side dishes, and appetizers are much less sweet. This suggests that, for our future prediction problem, nutrition alone can go a long way towards telling courses apart.

<iframe
  src="assets/rating-healthy.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Recipes that are tagged “healthy” are slightly less likely to average a perfect 5 stars than recipes without the tag (56% vs. 59%), and slightly more likely to have lower averages. Later, we test whether this difference could be due to chance in “Hypothesis Testing”.

### Interesting Aggregates

Below is a summary of each course (medians unless otherwise noted):

| course | n_recipes | median_minutes | median_ingredients | median_sugar | median_protein | mean_avg_rating |
| --- | --- | --- | --- | --- | --- | --- |
| main-dish | 23628 | 45 | 10 | 18 | 55 | 4.59 |
| desserts | 13211 | 45 | 8 | 94 | 8 | 4.58 |
| side-dishes | 7598 | 35 | 8 | 14 | 11 | 4.66 |
| appetizers | 5250 | 28 | 8 | 8 | 14 | 4.67 |
| beverages | 4446 | 5 | 5 | 56 | 1 | 4.74 |

The courses differ in clear ways. Main dishes are high in protein and have the most ingredients, desserts are high in sugar, and beverages are often quick (5 minutes) and simple. Beverages are also rated the highest on average, while main dishes and desserts sit at the bottom.

Within each course, we also compared the mean average rating of recipes tagged “healthy” vs. those without the tag:

| course | not_tagged_healthy | tagged_healthy | difference |
| --- | --- | --- | --- |
| main-dish | 4.598 | 4.523 | -0.075 |
| desserts | 4.593 | 4.497 | -0.096 |
| side-dishes | 4.671 | 4.617 | -0.054 |
| appetizers | 4.677 | 4.655 | -0.022 |
| beverages | 4.739 | 4.748 | 0.009 |

The “healthy” rating gap is largest for desserts and main dishes, and disappears for beverages. In other words, people seem to rate healthy versions of indulgent dishes (like dessert) lower, but don’t penalize healthy drinks.

---

## Assessment of Missingness

### NMAR Analysis

We believe the `rating` column is likely **NMAR** (not missing at random). Whether a reviewer leaves stars may depend on the rating they *would* have given: someone who had a disappointing experience, or who changed the recipe so much that rating it doesn't feel fair, may be more likely to leave a comment without stars. In that case, the chance that a rating is missing depends on the missing rating itself. To explain this missingness, we would want additional data, such as whether the reviewer said they modified the recipe, or the sentiment of the written review. If the missingness could be explained by those, it would be MAR instead.

### Missingness Dependency

Next, we tested whether the missingness of `avg_rating` (missing for 2,609 recipes whose reviews never included stars) depends on other columns, using permutation tests with 1,000 shuffles and a significance level of 0.05.

**Submission year.** Using the total variation distance (TVD) between the distribution of submission years for recipes with and without a missing rating, we got an observed TVD of 0.112 and a **p-value below 0.001**, so we reject the null hypothesis: the missingness of `avg_rating` **depends on submission year**. Only about 2–3% of recipes submitted in 2008–2011 have no rating, compared to about 25% of recipes submitted in 2017. This makes sense: newer recipes have had less time to be tried and reviewed.

<iframe
  src="assets/missing-by-year.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

**Sodium.** Using the absolute difference in mean sodium between recipes with and without a missing rating, we got an observed difference of 0.35 (% daily value) and a **p-value of 0.88**, so we fail to reject the null hypothesis: the missingness of `avg_rating` **does not appear to depend on sodium**.

<iframe
  src="assets/missing-sodium-perm.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

---

## Hypothesis Testing

We tested whether recipes tagged "healthy" are rated lower than other recipes.

- **Null hypothesis:** Recipes tagged "healthy" and recipes without that tag have the same mean average rating; any observed difference is due to random chance.
- **Alternative hypothesis:** Recipes tagged "healthy" have a lower mean average rating than recipes without that tag.
- **Test statistic:** mean average rating of healthy-tagged recipes − mean average rating of other recipes.
- **Significance level:** 0.05

We used a **permutation test** because we are comparing two groups from the same dataset, and ratings are very skewed, so methods that assume a normal distribution aren't a good fit. We used a **one-sided** test with a signed difference in means because our question is specifically whether healthy recipes are rated *lower*.

Healthy-tagged recipes averaged 4.590 stars (13,342 recipes) versus 4.632 for other recipes (67,831 recipes), an observed difference of **−0.042**. None of the 1,000 simulated differences was as low as the observed one, so the **p-value was below 0.001**, and we **reject the null hypothesis**. The data suggest that recipes tagged "healthy" tend to receive slightly lower ratings. However, the difference is small in practical terms (about 0.04 stars), and since this is observational data, it doesn't mean the "healthy" label *causes* lower ratings.

<iframe
  src="assets/healthy-perm.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

---

## Framing a Prediction Problem

We predict a recipe's **course**: main dish, dessert, side dish, appetizer, or beverage. This is a **multiclass classification** problem. The response variable is the `course` column we created from each recipe's tags. We chose it because knowing what kind of dish a recipe is matters for how it gets organized and recommended, and a model that can infer it from the recipe itself could label recipes whose authors didn't tag a course.

We evaluate models with the **macro F1-score**. The courses are imbalanced (main dishes make up about 44% of labeled recipes), so accuracy would mostly reflect how well a model does on main dishes; a model that always guesses "main dish" already gets 44% accuracy. Macro F1 computes the F1-score for each course and averages them equally, so the model has to do well on small courses like beverages and appetizers too.

At the time of prediction, we only use information known when a recipe is posted: its nutrition, cooking time, number of ingredients and steps, and ingredient list. We don't use the recipe's tags (since the label comes from them) or anything from reviews. We split the 54,095 labeled recipes (with complete features) into a training set (75%) and a test set (25%), keeping the same mix of courses in both.

---

## Baseline Model

Our baseline model is a **decision tree classifier** with default settings, built in a single sklearn Pipeline. It uses five features from three original columns:

- `sugar`, `protein`, and `calories` (from `nutrition`)
- `minutes`
- `n_ingredients`

All five are **quantitative** (0 ordinal, 0 nominal), so no encoding was needed and they were passed through unchanged.

On the test set, the baseline achieves a **macro F1-score of 0.565** (accuracy 0.657), far better than always guessing "main dish" (macro F1 of 0.122). However, we don't think it's a good model yet. It scores a perfect 1.0 on the training set, which shows it is **overfitting**: with no depth limit, the tree memorizes the training recipes. It also struggles on appetizers (F1 of 0.27) and side dishes (F1 of 0.36), whose nutrition looks similar to main dishes.

---

## Final Model

For our final model, we used a **random forest classifier** and added new features:

- **Ingredient indicators:** a 1/0 column for each ingredient that appears in at least 300 training recipes. What goes into a recipe is the most direct sign of what kind of dish it is: chocolate and flour point toward desserts, chicken and ground beef toward main dishes, and ice or vodka toward beverages. This is especially useful for telling apart courses with similar nutrition, like appetizers and side dishes.
- **Sugar-to-protein ratio:** sugar ÷ (protein + 1). Desserts and drinks are sweet but low in protein, while main dishes are the reverse, so this ratio captures the sweet-vs-savory split in a single number.
- **More nutrition and recipe details:** total fat, saturated fat, sodium, carbohydrates, and number of steps. For example, salty appetizers and sides differ from sweet desserts in sodium, and drinks usually have very few steps.

We didn't rescale any columns, since tree-based models only care about the order of values and scaling wouldn't change their predictions.

We tuned three hyperparameters using **GridSearchCV** with 3-fold cross-validation on the training set, scored with macro F1:

- `max_depth` (15, 30, or no limit): limits how complex each tree can get, to avoid the overfitting we saw in the baseline.
- `n_estimators` (100 or 200): the number of trees; more trees give more stable predictions.
- `class_weight` (none or "balanced"): whether to give smaller courses more weight during training, which can help macro F1.

The best combination was **max_depth = 30, n_estimators = 200, and class_weight = "balanced"** (cross-validated macro F1 of 0.758). We then refit that model on the full training set and evaluated it on the same test set as the baseline.

The final model's test **macro F1 is 0.763** (accuracy 0.826), up from **0.565** for the baseline. Every course improved, especially the ones the baseline struggled with:

| Course | Baseline F1 | Final F1 |
|---|---|---|
| desserts | 0.72 | 0.91 |
| main-dish | 0.80 | 0.88 |
| beverages | 0.67 | 0.85 |
| side-dishes | 0.36 | 0.65 |
| appetizers | 0.27 | 0.53 |

<iframe
  src="assets/confusion-matrix.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The confusion matrix shows that most remaining mistakes are between appetizers, side dishes, and main dishes, which makes sense, since a dish like a salad or stuffed mushrooms could reasonably be any of these.

---

## Fairness Analysis

We asked: **does our final model perform worse for simple recipes (7 or fewer ingredients) than for complex recipes (8 or more)?** Since ingredient indicators are the biggest addition in our final model, a recipe with only a few ingredients gives the model less to work with.

- **Group X:** simple recipes (7 or fewer ingredients). **Group Y:** complex recipes (8 or more ingredients).
- **Evaluation metric:** macro F1-score.
- **Null hypothesis:** Our model is fair. Its macro F1-score for simple and complex recipes is roughly the same, and any differences are due to random chance.
- **Alternative hypothesis:** Our model is unfair. Its macro F1-score for simple recipes is lower than for complex recipes.
- **Test statistic:** macro F1 (complex) − macro F1 (simple).
- **Significance level:** 0.05

On the test set, the model's macro F1 was **0.762 for simple recipes** and **0.739 for complex recipes**, an observed difference of −0.024. Across 1,000 permutations of the group labels, the **p-value was 0.999**, so we **fail to reject the null hypothesis**. We found no evidence that the model performs worse for simple recipes; if anything, it did slightly better on them, perhaps because simple recipes like drinks and basic desserts have very distinctive ingredients.

<iframe
  src="assets/fairness-perm.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>
