# 📘 MEXE Electives 2: Final Project on Machine Learning

## 🔹 Project Overview

Each pair will take the **cleaned dataset from your midterm project**, choose a machine learning model that fits your topic, train it, evaluate it, and test it on new data. You will then record a **video of the testing** and put the link in your repository.

- You do not look for a new dataset. You use your own midterm dataset.
- Choose **Linear Regression**, **Logistic Regression**, or another machine learning model that suits your topic.
- Work in **Google Colab**, upload to the **central GitHub repository**.
- Each pair keeps their own folder, named the same way as the midterm:

  ```
  <Pair1Surname>_<Pair2Surname>_<Topic>
  ```

---

## 📅 Deadline

- **Final Submission (GitHub):** Sunday, **December 13, 2026, until 11:59 PM**.

Everything is submitted through GitHub. The notebook, the README and the video link must all be in your folder by the deadline.

---

## 📂 Repository Structure

```
MEXE_E2_Final/
│
├── Pair1Surname_Pair2Surname_Topic/
│   ├── notebooks/
│   │   └── Topic_Final_Pair1Surname_Pair2Surname.ipynb
│   ├── data/
│   │   └── cleaned_dataset.csv      # the cleaned file from your midterm
│   ├── results/
│   │   ├── metrics.png              # screenshot of your metrics output
│   │   └── actual_vs_predicted.png  # or confusion matrix image
│   ├── README.md                    # pair project summary, with the video link
│   └── requirements.txt
│
├── Pair1Surname_Pair2Surname_Topic/
│   └── ...
```

---

## 📝 Student Instructions

### Step 1. Choose Your Model

Look at what your topic is asking for, then choose:

- **Linear Regression**, if you are predicting a **number**. Example: predicting power output, temperature, price, or yield.
- **Logistic Regression**, if you are predicting a **class or a label**. Example: pass or fail, defective or good, benign or malignant.
- **Another model**, if neither fits. You may use decision tree, random forest, KNN, SVM, or k-means. **Message me first and tell me which model and why.** Do not change models after I approve it.

Write your reason in the README. "Because it was easier" is not a reason. Say what your target column is and why that kind of model is the right one for it.

### Step 2. Prepare Your Data

- Load the **cleaned dataset from your midterm**, not the raw one. Your midterm preprocessing is the starting point.
- Split your data into inputs and output, the same way as the lecture notebooks:

  ```python
  X = dataset.iloc[:, :-1].values
  y = dataset.iloc[:, -1].values
  ```

  Adjust the column positions to your own dataset.
- Create the training set and the test set:

  ```python
  from sklearn.model_selection import train_test_split
  X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)
  ```

- If your model needs feature scaling, fit the scaler on the **training set only**, then transform the test set with the same scaler:

  ```python
  from sklearn.preprocessing import StandardScaler
  sc = StandardScaler()
  X_train = sc.fit_transform(X_train)
  X_test_scaled = sc.transform(X_test)
  ```

  Never fit the scaler on the whole dataset. That leaks the test data into the training.

### Step 3. Build and Train the Model

- Import the model, create it, and fit it on the training set. Follow the lecture notebook for your chosen model.
- Add a short markdown note above each code block saying what that block does.

### Step 4. Evaluate the Model

Use the metrics that match your kind of model. See the Evaluation Requirements below.

### Step 5. Test the Model on New Data

- Predict the test set and compare against the real values.
- Then predict **at least three new data points** that are not in your dataset. Make up realistic input values for your topic and write down what each input means.
- Say in words whether the prediction makes sense for your topic. A model can run without error and still give an answer that is nonsense for the real system.

### Step 6. Record the Video

Record a video of your **testing**, not a slideshow. See the Video Requirements below.

### Step 7. Upload to GitHub

Create your pair folder and include:

- **Notebook** in `notebooks/`
- **Cleaned dataset** in `data/`
- **Metric screenshots** in `results/`
- **README.md** using the template below, with the **video link in section 1**
- **requirements.txt** listing your libraries

---

## 🤖 Model Requirements

Your notebook must contain all of these, in order:

1. Loading the cleaned midterm dataset
2. Inputs and output separated
3. Training set and test set created
4. Feature scaling, if your model needs it
5. Model built and trained
6. Predictions made on the test set
7. Metrics computed
8. At least three new data points tested
9. A short written conclusion

---

## 📏 Evaluation Requirements

**If you used Linear Regression or any model that predicts a number:**

- R squared
- Adjusted R squared, using:

  ```python
  k = X_test.shape[1]
  n = X_test.shape[0]
  adj_r2 = 1 - (1 - r2) * (n - 1) / (n - k - 1)
  ```

- A plot of actual values against predicted values

**If you used Logistic Regression or any model that predicts a class:**

- Confusion matrix
- Accuracy
- A short reading of the confusion matrix in words: how many were correct, how many were missed, and which mistake is worse for your topic

**For any model:** say in one or two sentences whether the score is good enough for your topic, and why. A number on its own is not an answer.

---

## 🎥 Video Requirements

- **Length: 5 to 8 minutes.**
- Record your screen with the notebook open and running. Do not record a slideshow.
- **Both members must speak.**
- Show, in this order:
  1. Your topic and your target column, 30 seconds
  2. Which model you chose and why, 1 minute
  3. The notebook running: training, then the metrics appearing on screen
  4. Your three new data points being typed in and predicted, one at a time
  5. Whether each prediction makes sense for your topic
  6. One limitation of your model
- Upload to YouTube as **unlisted**, or to Google Drive with sharing set so **anyone with the link can view**. Check the link in a private browser window before you submit. A link I cannot open is a missing video.
- Put the link in **section 1 of your README**.

**No video link in the README means no grade for the video and the testing sections.**

---

## ✅ Grading (100 pts)

- Model choice and justification: 10 pts
- Data preparation from the midterm dataset: 10 pts
- Model building and training: 15 pts
- Evaluation and metrics: 25 pts
- Testing on new data points: 10 pts
- Limitations and responsible use: 10 pts
- Video presentation of the testing: 15 pts
- Repository and documentation: 5 pts

A notebook that does not run gets no marks for building, evaluation or testing. Check it in a fresh Colab before you submit.

---

# 📑 Group README Template

Each pair must include a `README.md` file inside their folder. Use this format:
# Star Player in the 2026 FIFA World Cup: Final Project (Machine Learning)

## 1. Group Information
- **Group Name:** Individual (no partner)
- **Members:** Añonuevo, Jake Arvey S.
- **Topic:** Star Player in the 2026 FIFA World Cup (Theme: Entertainment)
- **Video Link:** `[PASTE YOUR YOUTUBE (UNLISTED) OR GOOGLE DRIVE LINK HERE]`

## 2. Dataset
- **Dataset Title:** FIFA World Cup 2026 Player Performance
- **Source (URL or reference):** https://www.kaggle.com/datasets/rauffauzanrambe/fifa-world-cup-2026-player-performance-dataset
- **Where the cleaned file came from:** My midterm project (`Anonuevo_StarPlayer`, notebook `StarPlayer_Midterm_Anonuevo.ipynb`). The file is the player-level table `worldcup2026_players_star.csv`, saved as `data/cleaned_dataset.csv`.
- **Number of rows and columns after cleaning:** 1,248 rows x 17 columns (one row per player who played at least one match). The raw match-level data had 54,600 rows x 75 columns.

## 3. The Prediction Problem
- **Target column:** `log_market_value` (the log of `market_value_eur`)
- **Input columns:** `age`, `avg_rating`, `avg_creativity`, `avg_clutch`, `goals`, `assists`, `matches`, `motm`, and `position` (one-hot encoded).
- **Left out:** `star_score` and `is_star` (built from the target, so they would leak the answer), `market_value_eur` (same target in euros), `goal_contributions` (just goals + assists), and identifier columns.
- **Is this a number or a class?** A number (market value in euros, modelled on the log scale).

## 4. Model
- **Model used:** Linear Regression (scikit-learn)
- **Why this model fits our target column:** The target is a continuous number, so Linear Regression is the right kind of model. In the midterm, rating and log market value were strongly correlated (r = 0.80), which suggests a roughly straight-line relationship. I use the log of market value because the raw value is heavily right-skewed (skew 2.98 raw vs 0.23 after log).
- **Feature scaling used:** No. Linear Regression gives the same predictions with or without scaling, and keeping the original units makes the coefficients easier to read. No scaler means no risk of test data leaking into training.

## 5. Results
- **Metrics (test set, 250 players, 11 inputs):**
  - R squared = **0.7169**
  - Adjusted R squared = **0.7038**
  - MAE = 0.49 log units (about EUR 10.8 million) and RMSE = 0.62 log units
- **What the numbers mean for our topic:** The model explains about 72% of the variation in market value for players it has not seen, so performance, age and position do predict value fairly well. The typical error (about EUR 10.8 million) is as large as the median market value (EUR 10.2 million), so it is good enough to rank players and estimate a rough value tier, but not to price a real transfer. It also underestimates the most valuable players, as the plot shows.

![Metrics](results/metrics.png)

![Actual vs predicted](results/actual_vs_predicted.png)

## 6. Testing on New Data
All inputs were chosen inside the real range of the dataset. The real market values have a median of EUR 10.2 million, a 90th percentile of EUR 50.6 million and a maximum of EUR 200 million.

| # | Player | Inputs | Predicted market value | Makes sense? |
|---|--------|--------|------------------------|--------------|
| 1 | A (young star forward) | age 24, rating 7.4, creativity 75, clutch 60, 15 goals, 6 assists, 30 matches, 3 MOTM, Forward | EUR 111.7 million | Yes. Near-top rating and many goals put him far above the 90th percentile. Least certain, since the model underestimates top players. |
| 2 | B (veteran defender) | age 31, rating 6.2, creativity 30, clutch 55, 1 goal, 2 assists, 26 matches, 0 MOTM, Defender | EUR 7.6 million | Yes. Median rating and no standout stats put him a little below the median player. |
| 3 | C (reserve goalkeeper) | age 28, rating 6.0, creativity 30, clutch 54, 0 goals, 0 assists, 10 matches, 0 MOTM, Goalkeeper | EUR 4.2 million | Yes. Below-median rating, fewer matches, and goalkeepers have a lower baseline value. |

## 7. Limitations and Responsible Use
- **What this model should not be used for:** Real transfer fees, contract negotiations, scouting decisions or betting. It is a classroom model for exploring how performance relates to market value.
- **Who could be harmed if the prediction is wrong, and how badly:** Players could be undervalued or overvalued in a discussion, and anyone who relied on the number for money decisions could lose out. In this project the harm is low because the model is only used for learning, but it would be serious in a real system.
- **What in the data could make the model unfair or biased:**
  - The dataset appears to be simulated (flat performance across dates, stage labels spread over the whole tournament), so it may not reflect the real football market.
  - Goalkeepers have the most non-appearances (67%), so their data is thinner.
  - Market value may already reflect nationality, club prestige or fame that the model cannot see.
  - The model fits some positions better than others. On the test set the average error is higher for goalkeepers (0.57 log units) and defenders (0.52) than for forwards (0.47) and midfielders (0.46) (see Step 9 of the notebook).
- **What you would need before anyone could trust this in a real system:** Real match data, many more variables (injuries, contract length, club), checks of accuracy per position and per team, comparison with actual transfer fees, and review by football experts.

## 8. Key Insights
1. **Average rating is the strongest input** for market value: each extra rating point raises the predicted log value by about 1.7. Age, matches and assists add almost nothing once performance is known.
2. **Position matters after rating is accounted for.** Compared with defenders, forwards are valued about 0.16 log units higher, while goalkeepers are about 0.22 lower and midfielders about 0.07 lower.
3. **The model is a rough estimator.** R squared is 0.72, but the typical error (about EUR 10.8 million) is as large as the median market value, and the model underestimates the most valuable players.
4. **Goals have a slightly negative coefficient (-0.02)** even though goals and value go together. This is because goals are already captured by rating, so the two inputs overlap (multicollinearity).
5. **The data looks simulated,** so the findings describe this dataset and not necessarily the real football market.

## 9. How to Run
1. Open `notebooks/StarPlayer_Final_Anonuevo.ipynb` in Google Colab.
2. Install dependencies from `requirements.txt` (`pip install -r requirements.txt`).
3. Upload `data/cleaned_dataset.csv` when the notebook asks, then run all cells from top to bottom.
