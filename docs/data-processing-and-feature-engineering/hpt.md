# Hyperparameter Optimization

![Image](../../images/hp-01.png)

<br/>

- We can control the ML process via different parameters. These are known as `Hyperparameters`
- Modals already uses default hyperparamaters comes along with it.We can saw these default hyperparameters from scikitlearn doc
- But the issue is when we have more parameters it will gets a lot of time to tune those parameters. For that we can use below things related to automate findings
    - **GridSearchCV**
    - **RandomizedSearchCV**

<br/>

## GridSearchCV

![Image](../../images/hp-02.png)

It combines an exhaustive grid search with cross-validation to test every possible combination of user-specified settings and select the highest-performing model.

**How it works**

• **Parameter Grid Creation**: You define a dictionary of hyperparameters and a list of candidate values you want to test for each.
• **Exhaustive Evaluation**: The tool builds a model for every possible combination of those values. For example, testing 3 values for one setting and 4 values for another creates 12 total combinations.
• **Cross-Validation**: To prevent overfitting, it splits the training data into multiple subsets (folds). Each combination is trained and scored across all folds (5 folds by default) to calculate a reliable average performance score.

```py
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import GridSearchCV

# 1. Define the model and parameter grid
model = RandomForestClassifier()
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, None]
}

# 2. Initialize and run the search (tests 3 x 3 = 9 combinations across 5 folds)
grid_search = GridSearchCV(estimator=model, param_grid=param_grid, cv=5, scoring='accuracy')
grid_search.fit(X_train, y_train)

# 3. View the best settings and evaluate on unseen test data
print("Best Parameters:", grid_search.best_params_)
test_accuracy = grid_search.score(X_test, y_test)
```

<br/>

**Pros and Cons**

• **Guaranteed Thoroughness**: Because it checks every combination in your grid, it will not miss the optimal setting within your defined boundaries.
• **High Computational Cost**: Adding new parameters multiplies the total number of training runs. Large grids with many folds can take a very long time to run, making alternatives like RandomizedSearchCV better for massive search

```
This gets lot of time because it needs to check all the possible scenarios. But it will give the best hyperparameters
```

<br/>

## RandomizedSearchCV

![Image](../../images/hp-03.png)

finds strong model settings by testing a fixed number of random combinations rather than trying every possible option. Like GridSearchCV, it pairs this search strategy with cross-validation to evaluate each candidate reliably and avoid overfitting.

**How it works**

Instead of checking every point on a rigid grid, RandomizedSearchCV samples randomly from your search space based on a budget you control:

• **Parameter Distributions**: You define a dictionary (param_distributions) using either lists of discrete choices or continuous probability distributions (such as uniform or randint from scipy.stats).
• **Random Sampling**: You set an exact iteration budget using the n_iter parameter (10 by default). The tool picks that many random combinations to test, regardless of how large your search space is.
• **Cross-Validation**: Just like GridSearchCV, it splits the training data into folds and evaluates each randomly chosen combination across all folds to find the top performer.


```py
from scipy.stats import randint
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import RandomizedSearchCV

# 1. Define the model and parameter distributions
model = RandomForestClassifier()
param_dist = {
    'n_estimators': randint(50, 500),
    'max_depth': [5, 10, 20, None],
    'min_samples_split': randint(2, 20),
}

# 2. Run 15 random trials across 5 cross-validation folds
random_search = RandomizedSearchCV(
    estimator=model,
    param_distributions=param_dist,
    n_iter=15,
    cv=5,
    scoring='accuracy',
    random_state=42,
)
random_search.fit(X_train, y_train)

# 3. View the best settings and evaluate
print('Best Parameters:', random_search.best_params_)
test_accuracy = random_search.score(X_test, y_test)
```

This is superfast instead of using GridSearchCV. Randomly select depend on the user given count. But may be it can lose the better hyperparamaters

**Why It Is Often Preferred**

• **Decoupled Runtime**: You can expand your search ranges without increasing compute time, because total runtime depends strictly on n_iter and cv.
• **Better Exploration**: In machine learning, some hyperparameters matter much more than others. Grid search wastes trials re-testing identical values of an important parameter while varying an unimportant one, whereas random search explores unique values of every parameter on every trial.
• **Combined Workflow**: Many practitioners run RandomizedSearchCV first over a broad range to locate a promising region, then run a narrow GridSearchCV around those winning values to fine-tune the final model.

<br/>

## GridSearchCV vs. RandomizedSearchCV

| Feature | GridSearchCV | RandomizedSearchCV |
| :--- | :--- | :--- |
| **Search Strategy** | Exhaustively tests **every** combination. | Tests a **random sample** of combinations. |
| **Runtime Control** | Scales exponentially as you add parameters. | Fixed and predictable via `n_iter`. |
| **Parameter Inputs** | Discrete lists of values (`param_grid`). | Lists or statistical distributions (`param_distributions`). |
| **Best Use Case** | Small search spaces with few parameters. | Large search spaces or continuous parameters. |
