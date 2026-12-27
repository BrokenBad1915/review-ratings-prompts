# Does prompt wording make an LLM a better judge?

In December 2025, three prompts asked DeepSeek V3.2 to guess the star rating of the same 200 Yelp reviews.

| Prompt | Exact rating guessed | Valid JSON |
|---|---|---|
| Short and strict | 61% | 100% |
| Step by step | 64% | 100% |
| Star ratings explained, plus one example | 63% | 100% |

**There is no winner.** With 200 reviews, each score could move by about 7 points either way, which is far more than the gap between the prompts. [This page](https://ronit-mehta.vercel.app/work/prompts/) shows how many reviews it would take to tell them apart.

## What's in this repo

- `Yelp_Review_Task/`: the experiment (`task1.ipynb`), the 10,000 reviews it samples from and a written report
- `app.py`: a small feedback form. Gemini replies to each review, sums it up and suggests a next step
- `pages/admin_dashboard.py`: a dashboard of the feedback collected
- `data.json`: sample feedback

## Run the feedback app

You need your own Gemini API key. Save it in `.streamlit/secrets.toml`, and don't upload that file:

```toml
GOOGLE_API_KEY = "your key"
```

Then:

```
pip install -r requirements.txt
streamlit run app.py
```

The notebook needs an OpenRouter key instead. Set it as an environment variable called `OPENROUTER_API_KEY` before you start Jupyter.
