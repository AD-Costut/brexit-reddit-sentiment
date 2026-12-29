# Brexit, then and now

**What did Reddit feel about Brexit, and has the mood changed?** This project collects comments from [r/brexit](https://www.reddit.com/r/brexit/), measures how positive or negative they are, and compares the subreddit's most popular posts of all time with the most popular posts from June 2023 to June 2024, when the project was made. In the charts, "this year" means that last period.

![Average sentiment, close to Brexit and this year](images/sentiment-comparison.png)

## What we found

| Average score per post | Close to Brexit | June 2023 – June 2024 |
|---|---|---|
| AFINN | **0.13** | **-0.01** |
| VADER (NLTK) | **0.10** | **0.06** |

- **The mood went down.** Both methods give a lower score for the recent posts, and AFINN moves from slightly positive to slightly negative.
- **The topics changed.** Germany, blame and immigration stand out in the older comments. In the recent ones, people talk more about voting and how they voted.
- **The EU is always there.** "eu", "brexit" and "uk" are the three most important words in both periods.

The scores are close to zero and come from 20 posts per period, so they show a trend in this community, not the opinion of the whole UK.

## Charts

### Sentiment for each post

Every point is one post. Above the red line is positive, below it is negative.

| Close to Brexit | June 2023 – June 2024 |
|:---:|:---:|
| ![Sentiment close to Brexit](images/sentiment-then.png) | ![Sentiment this year](images/sentiment-now.png) |

### Who and what people talk about

The people, places and organisations mentioned most often, found with spaCy.

| Close to Brexit | June 2023 – June 2024 |
|:---:|:---:|
| ![Entities close to Brexit](images/entities-then.png) | ![Entities this year](images/entities-now.png) |

### Words in the positive comments

| Close to Brexit | June 2023 – June 2024 |
|:---:|:---:|
| ![Positive words close to Brexit](images/positive-then.png) | ![Positive words this year](images/positive-now.png) |

Phrases such as "civil discussion" come from the automatic moderator message under each post.

## How it works

1. **Collect:** the Reddit API gives the top 20 posts for each period, with up to 20 comments per post.
2. **Clean:** stop words and punctuation are removed and the text is made lowercase.
3. **Score:** every comment gets two scores, one from the AFINN word list and one from VADER.
4. **Find the topics:** TF-IDF picks the most important words and spaCy finds the names.
5. **Compare:** the two periods are shown side by side in charts and word clouds.

## Built with

Python, Jupyter Notebook, PRAW (Reddit API), NLTK, spaCy, scikit-learn, pandas, Matplotlib, Plotly and WordCloud.

## Run it yourself

The easiest way is [Google Colab](https://colab.research.google.com/), where the notebook was made.

1. Open `Brexit.ipynb` in Colab.
2. Upload [`AFINN-en-165.txt`](https://github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-en-165.txt) next to the notebook.
3. Create a "script" app in your [Reddit app settings](https://www.reddit.com/prefs/apps) to get a client ID and a secret.
4. Run the cells in order. The first one asks for the ID and the secret, so they are never saved in the notebook.

You will get different numbers, because the top posts change over time.

*Team project, made by two students for a Data Mining course.*
