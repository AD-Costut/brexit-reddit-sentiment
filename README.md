# Brexit Reddit Sentiment Analysis

A data mining project that reads what people write about Brexit on Reddit and answers two questions:

- **Is the conversation positive or negative?**
- **How has it changed over time?**

It compares two sets of posts from [r/brexit](https://www.reddit.com/r/brexit/):

| Set | Posts |
|---|---|
| **Close to Brexit** | The 20 most popular posts of all time |
| **This year** | The 20 most popular posts from June 2023 to June 2024, when the project was made |

## The answer

![Average sentiment for both periods](images/sentiment-comparison.png)

**Recent comments are more negative.** Two different methods agree:

| Method | Close to Brexit | This year | Change |
|---|:---:|:---:|:---:|
| AFINN | 0.13 | -0.01 | ⬇ |
| VADER | 0.10 | 0.06 | ⬇ |

A score above 0 is positive and a score below 0 is negative. All the averages are close to 0, and the sample is small, so this shows the mood of one community and not of the whole UK.

## A closer look

<details open>
<summary><b>Sentiment, post by post</b></summary>
<br>

**Close to Brexit**

![Sentiment of each post, close to Brexit](images/sentiment-then.png)

**This year**

![Sentiment of each post, this year](images/sentiment-now.png)

</details>

<details open>
<summary><b>Most mentioned names</b></summary>
<br>

The EU comes first in both periods. Germany is second in the older posts and drops out of the top 10 in the recent ones.

**Close to Brexit**

![Most mentioned names, close to Brexit](images/entities-then.png)

**This year**

![Most mentioned names, this year](images/entities-now.png)

</details>

<details open>
<summary><b>Word clouds of the positive comments</b></summary>
<br>

Immigration stands out in the older comments. Phrases like "civil discussion" come from the automatic moderator message.

**Close to Brexit**

![Positive words, close to Brexit](images/positive-then.png)

**This year**

![Positive words, this year](images/positive-now.png)

</details>

## From Reddit to charts

| Step | What happens | Tool |
|:---:|---|---|
| 1 | Download the posts and up to 20 comments from each | PRAW |
| 2 | Remove punctuation and common words | NLTK |
| 3 | Score every comment | AFINN and VADER |
| 4 | Find the most important words | TF-IDF, scikit-learn |
| 5 | Find people, places and organisations | spaCy |
| 6 | Draw the charts and word clouds | Matplotlib, Plotly, WordCloud |

## Run the notebook

1. Open `Brexit.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload the [AFINN word list](https://github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-en-165.txt) as `AFINN-en-165.txt`.
3. Create a "script" app in the [Reddit app settings](https://www.reddit.com/prefs/apps).
4. Run all the cells and enter the client ID and secret when asked.

The results will be different from the ones above, because the most popular posts keep changing.
