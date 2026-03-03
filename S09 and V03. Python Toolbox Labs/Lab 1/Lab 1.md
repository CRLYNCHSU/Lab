# Guided Labs: Python Toolbox (Iterators, Comprehensions, Generators)

<details><summary><strong>Table of Contents (click to expand)</strong></summary>

- [Lab 1 (Easy): Fast Tweet Triage with Iteration + Comprehensions](#lab-1-easy-fast-tweet-triage-with-iteration--comprehensions)
  - [Introduction](#lab-1-introduction)
  - [What you need to know](#lab-1-what-you-need-to-know)
  - [Challenge 1: Open the dataset and sanity-check your columns](#lab-1-challenge-1-open-the-dataset-and-sanity-check-your-columns)
  - [Challenge 2: Iterate with `enumerate()` to build a labeled preview](#lab-1-challenge-2-iterate-with-enumerate-to-build-a-labeled-preview)
  - [Challenge 3: A list-comprehension “cleaning pass” over tweet text](#lab-1-challenge-3-a-list-comprehension-cleaning-pass-over-tweet-text)
  - [Challenge 4: Dictionary comprehension for quick counts](#lab-1-challenge-4-dictionary-comprehension-for-quick-counts)
  - [Challenge 5: Generator expression for memory-friendly filtering](#lab-1-challenge-5-generator-expression-for-memory-friendly-filtering)
- [Lab 2 (Medium): Streaming Tweets with Generator Functions](#lab-2-medium-streaming-tweets-with-generator-functions)
  - [Introduction](#lab-2-introduction)
  - [What you need to know](#lab-2-what-you-need-to-know)
  - [Challenge 1: Build a CSV row generator](#lab-2-challenge-1-build-a-csv-row-generator)
  - [Challenge 2: One-pass sentiment counts (no pandas)](#lab-2-challenge-2-one-pass-sentiment-counts-no-pandas)
  - [Challenge 3: Compose generators to extract hashtags](#lab-2-challenge-3-compose-generators-to-extract-hashtags)
  - [Challenge 4: A reusable “top-k” function](#lab-2-challenge-4-a-reusable-top-k-function)
  - [Challenge 5: Streaming diagnostics and “early stop”](#lab-2-challenge-5-streaming-diagnostics-and-early-stop)
- [Lab 3 (Hard): Chunked Analytics on World Development Indicators](#lab-3-hard-chunked-analytics-on-world-development-indicators)
  - [Introduction](#lab-3-introduction)
  - [What you need to know](#lab-3-what-you-need-to-know)
  - [Challenge 1: Locate the WDI CSV and inspect the schema](#lab-3-challenge-1-locate-the-wdi-csv-and-inspect-the-schema)
  - [Challenge 2: Filter an indicator in chunks and reshape years](#lab-3-challenge-2-filter-an-indicator-in-chunks-and-reshape-years)
  - [Challenge 3: Build a chunked “country trend” function](#lab-3-challenge-3-build-a-chunked-country-trend-function)
  - [Challenge 4: Compute a cross-country ranking for one year](#lab-3-challenge-4-compute-a-cross-country-ranking-for-one-year)
  - [Challenge 5: A generator pipeline for multi-indicator extraction](#lab-3-challenge-5-a-generator-pipeline-for-multi-indicator-extraction)

</details>

---

## Lab 1 (Easy): Fast Tweet Triage with Iteration + Comprehensions

**Dataset download (Kaggle):** https://www.kaggle.com/datasets/zahranusratt/us-airline-twitter-sentiment-analysis-dataset

### Lab 1 Introduction

You will use the **US Airline Twitter Sentiment** dataset (a CSV of tweets labeled by sentiment). After downloading and unzipping, you will point Python at the unzipped folder on your machine and load the file `Tweets.csv` (or locate it programmatically).

Your objective is to practice the “Python Toolbox” ideas in the smallest realistic setting:

- Iteration as a *controlled walk through data* (`for`, `iter()`, `next()`)
- Helpful iterator tools (`enumerate()`, `zip()`)
- Comprehensions for *compact transformation and counting*
- Generator expressions for *lazy filtering* when you want one pass without materializing everything

---

### Lab 1 What you need to know

<details><summary><strong>Click to reveal: mini-chapter</strong></summary>

#### Goal and motivating question

Suppose that you have a dataset of airline tweets in a DataFrame named `tweets_df`. The motivating question is:

> “How can we scan, label, and summarize tweet content quickly—without writing bulky loops or accidentally exhausting our iterators?”

That question forces us to be precise about **what is a reusable source** (an *iterable*) versus **what is a one-time stream** (an *iterator*).

#### Conceptual model

An **iterable** is a source you can ask for a fresh iterator. A **list** and a **pandas Series** are typical iterables. In contrast, an **iterator** is the active stream that yields items one-by-one until it is exhausted.

- **Definition:** `iter(x)` produces an iterator from an iterable `x`.
- **Intuition:** Think of `iter(x)` as “open the spigot.”
- **Micro-example:** `it = iter(["a","b"]); next(it)` gives `"a"`.
- **Pitfall:** Once `it` is consumed, the spigot is dry. You must recreate it.

In this lab, you will iterate over `tweets_df["text"]` (tweet text) and also create small iterators (like those created by `zip()`).

#### Core patterns

**Pattern 1: “Index + value” using `enumerate()`**

- **Definition:** `enumerate(iterable, start=0)` yields `(index, value)` pairs.
- **Intuition:** It’s a built-in counter you do not manage by hand.
- **Micro-example:** `for i, x in enumerate(["a","b"], start=1): ...`
- **Pitfall:** If you call `list(enumerate_obj)` you consume it; reuse requires a new `enumerate(...)`.

We’ll use this to label preview lines like `0: <tweet text...>`.

**Pattern 2: “Parallel iteration” using `zip()`**

- **Definition:** `zip(a, b, ...)` yields tuples aligning items by position.
- **Intuition:** It’s a zipper that closes two sequences into paired rows.
- **Micro-example:** `zip(["a","b"], [1,2]) -> ("a",1), ("b",2)`
- **Pitfall:** `zip()` stops at the shortest input; if lengths mismatch, items at the end disappear.

We’ll use `zip(sentiments, airlines)` to create a quick paired preview.

**Pattern 3: Transform/filter with comprehensions**

- **Definition:** A list comprehension is `[output_expr for item in iterable if condition]`.
- **Intuition:** “Build a new list by saying what each element should look like.”
- **Micro-example:** `[x.strip() for x in [" a ", "b "]] -> ["a","b"]`
- **Pitfall:** Over-nesting makes code unreadable; also, you are materializing a full list in memory.

We’ll build `clean_texts` from `tweets_df["text"]`.

**Pattern 4: Lazy filtering with generator expressions**

- **Definition:** A generator expression is `(output_expr for item in iterable if condition)`.
- **Intuition:** Like a comprehension, but it produces values only when asked.
- **Micro-example:** `gen = (x*x for x in range(10)); next(gen)` gives `0`.
- **Pitfall:** A generator is exhausted after one pass—if you convert it to a list once, it is empty the next time.

We’ll create a generator `neg_tweets_gen` that yields negative tweets without storing them all.

#### Applied walkthrough (no answers)

1. Load the dataset into `tweets_df` and inspect columns like `airline_sentiment`, `airline`, and `text`.
2. Create a short labeled preview using `enumerate(tweets_df["text"].head(5))`.
3. Build `clean_texts` using a list comprehension that normalizes spacing and lowercases.
4. Build a dictionary `sentiment_counts` (keys = unique sentiment labels) without writing a full loop that appends.
5. Create a generator `neg_tweets_gen` that yields tweet texts where `airline_sentiment == "negative"`, and consume only the first few items.

#### Common mistakes and debugging

- **“Why is my iterator empty?”** You likely consumed it already with `list(...)`, `*it`, or a prior loop. Recreate the iterator.
- **“KeyError: 'text'”** Print `tweets_df.columns` and verify the column names match exactly.
- **“My comprehension is unreadable”** Convert it back to a `for` loop, then refactor once you understand the logic.
- **“zip lost items”** Compare lengths of the inputs; remember `zip` stops at the shortest iterable.

#### Summary + checklist

By the end of Lab 1, you should be able to:

- [ ] Explain “iterable vs iterator” in one sentence, with a concrete example using `iter()` and `next()`.
- [ ] Use `enumerate()` to produce index/value pairs without manual counters.
- [ ] Use `zip()` to align related sequences (and remember the “shortest wins” rule).
- [ ] Write a readable list comprehension to transform text into `clean_texts`.
- [ ] Use a generator expression for one-pass filtering (`neg_tweets_gen`), and explain exhaustion.

</details>

---

### Lab 1 Challenge 1: Open the dataset and sanity-check your columns

**Task (instructions only)**

1. Set `data_dir` to the local folder where you unzipped the Kaggle download.
2. Locate `Tweets.csv` inside `data_dir` (use `pathlib.Path.rglob` so you do not need the exact subfolder name).
3. Read the CSV into a DataFrame named `tweets_df`.
4. Print:
   - the DataFrame shape
   - the first 3 rows
   - the column names (as a Python list)
5. Create `sentiment_col = "airline_sentiment"` and `text_col = "text"` so you can reuse those names later.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `from pathlib import Path`
- `Path(data_dir).rglob("Tweets.csv")` (returns an iterator; wrap in `list(...)` once)
- `import pandas as pd`
- `pd.read_csv(csv_path)`
- `df.shape`, `df.head(3)`, `df.columns.tolist()`
- Gotcha: `rglob` yields paths; choose the first match carefully.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
from pathlib import Path
import pandas as pd

# 1) Point to your unzipped folder
data_dir = r"./DATA"  # <-- change this

# 2) Find Tweets.csv anywhere under data_dir
matches = list(Path(data_dir).rglob("Tweets.csv"))
if not matches:
    raise FileNotFoundError("Could not find Tweets.csv under data_dir. Check your unzip location.")
csv_path = matches[0]

# 3) Load
tweets_df = pd.read_csv(csv_path)

# 4) Inspect
print("csv_path:", csv_path)
print("shape:", tweets_df.shape)
print(tweets_df.head(3))
print("columns:", tweets_df.columns.tolist())

# 5) Reusable column-name variables
sentiment_col = "airline_sentiment"
text_col = "text"
```

</details>

---

### Lab 1 Challenge 2: Iterate with `enumerate()` to build a labeled preview

**Task (instructions only)**

1. Create `sample_texts` as `tweets_df[text_col].head(8).tolist()`.
2. Use `enumerate(sample_texts)` to build a list of strings named `preview_lines` where each line looks like:
   - `"0: <tweet text>"`
3. Print each line in `preview_lines`.
4. Repeat the same idea, but start numbering at 1 and store in `preview_lines_1based`.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `sample_texts = tweets_df[text_col].head(8).tolist()`
- `for i, txt in enumerate(sample_texts): ...`
- f-strings: `f"{i}: {txt}"`
- `enumerate(sample_texts, start=1)`
- Gotcha: `sample_texts` may contain `NaN`; consider `fillna("")` if needed.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
sample_texts = tweets_df[text_col].head(8).fillna("").tolist()

preview_lines = []
for i, txt in enumerate(sample_texts):
    preview_lines.append(f"{i}: {txt}")

for line in preview_lines:
    print(line)

print("\n--- 1-based indexing ---\n")

preview_lines_1based = []
for i, txt in enumerate(sample_texts, start=1):
    preview_lines_1based.append(f"{i}: {txt}")

for line in preview_lines_1based:
    print(line)
```

</details>

---

### Lab 1 Challenge 3: A list-comprehension “cleaning pass” over tweet text

**Task (instructions only)**

1. Create `raw_texts` from the first 200 values of `tweets_df[text_col]`:
   - convert to strings
   - replace missing values with `""`
2. Build `clean_texts` using a **single** list comprehension that:
   - lowercases
   - strips leading/trailing whitespace
   - replaces internal newlines (`"\n"`) with spaces
3. Create `lengths` using a list comprehension of `len(t)` for each cleaned text.
4. Print:
   - first 5 `clean_texts`
   - min/mean/max of `lengths` (compute mean as `sum(lengths)/len(lengths)`)

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `series = tweets_df[text_col].head(200).fillna("")`
- `raw_texts = [str(x) for x in series.tolist()]`
- `.lower()`, `.strip()`, `.replace("\n", " ")`
- `lengths = [len(t) for t in clean_texts]`
- Gotcha: keep it readable—one main transformation chain is fine.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
series = tweets_df[text_col].head(200).fillna("")
raw_texts = [str(x) for x in series.tolist()]

clean_texts = [
    t.lower().strip().replace("\n", " ")
    for t in raw_texts
]

lengths = [len(t) for t in clean_texts]

print("First 5 cleaned tweets:")
for t in clean_texts[:5]:
    print("-", t)

min_len = min(lengths) if lengths else 0
max_len = max(lengths) if lengths else 0
mean_len = (sum(lengths) / len(lengths)) if lengths else 0

print("\nLength stats (min/mean/max):", min_len, mean_len, max_len)
```

</details>

---

### Lab 1 Challenge 4: Dictionary comprehension for quick counts

**Task (instructions only)**

1. Create `sentiments` as the first 500 values of `tweets_df[sentiment_col]` with missing values dropped.
2. Compute the unique set of sentiments as `unique_sentiments`.
3. Build a dictionary `sentiment_counts` using a **dictionary comprehension** with:
   - keys: each label in `unique_sentiments`
   - values: the count of that label in `sentiments`
4. Print the dictionary, then print the labels sorted by decreasing count.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `sentiments = tweets_df[sentiment_col].head(500).dropna().tolist()`
- `unique_sentiments = set(sentiments)`
- Dict comp shape: `{k: some_value_for_k for k in iterable_of_keys}`
- Counting: `sentiments.count(k)`
- Sorting keys: `sorted(sentiment_counts, key=sentiment_counts.get, reverse=True)`
- Gotcha: `.count(...)` is `O(n)` each time; fine here, but not for huge data.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
sentiments = tweets_df[sentiment_col].head(500).dropna().tolist()
unique_sentiments = set(sentiments)

sentiment_counts = {label: sentiments.count(label) for label in unique_sentiments}

print("sentiment_counts:", sentiment_counts)

sorted_labels = sorted(sentiment_counts, key=sentiment_counts.get, reverse=True)
print("sorted labels (desc):", sorted_labels)
for lab in sorted_labels:
    print(lab, sentiment_counts[lab])
```

</details>

---

### Lab 1 Challenge 5: Generator expression for memory-friendly filtering

**Task (instructions only)**

1. Create `neg_mask` as a Boolean Series where `tweets_df[sentiment_col] == "negative"`.
2. Create an iterable of candidate texts `neg_texts_iterable` (do not convert to list yet).
3. Build a generator expression `neg_tweets_gen` that yields cleaned tweet texts (lowercase + strip) from the negative class only.
4. Consume only the first 10 items from the generator into a list named `first_10_neg`.
5. Explain (in a comment) what would happen if you tried to iterate `neg_tweets_gen` a second time.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Boolean filtering: `tweets_df.loc[mask, col]`
- `neg_texts_iterable = tweets_df.loc[neg_mask, text_col].fillna("")`
- Generator expression: `(expr for item in iterable)`
- Taking first k items: `import itertools; list(itertools.islice(gen, 10))`
- Gotcha: generators are exhausted after consumption.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
import itertools

neg_mask = tweets_df[sentiment_col] == "negative"
neg_texts_iterable = tweets_df.loc[neg_mask, text_col].fillna("")

neg_tweets_gen = (str(t).lower().strip() for t in neg_texts_iterable)

first_10_neg = list(itertools.islice(neg_tweets_gen, 10))
print("First 10 negative tweets (cleaned):")
for t in first_10_neg:
    print("-", t)

# If we try to iterate neg_tweets_gen again, it will be exhausted (likely yielding nothing),
# because generators produce items once and do not “rewind.”
```

</details>

---

## Lab 2 (Medium): Streaming Tweets with Generator Functions

**Dataset download (Kaggle):** https://www.kaggle.com/datasets/zahranusratt/us-airline-twitter-sentiment-analysis-dataset

### Lab 2 Introduction

In Lab 1 you mostly worked *in memory* (a DataFrame, a list of texts, and small iterators). In this lab, you will treat the CSV file itself as a **stream**.

You will build a generator function `read_tweets_rows(csv_path)` that yields one row at a time as a dictionary. Then you will compose generator pipelines to compute summary statistics (sentiment counts, hashtags, top-k terms) **in one pass** without loading all rows into memory.

Your objective is to become comfortable with this principle:

> “If you can loop, you can stream.”

---

### Lab 2 What you need to know

<details><summary><strong>Click to reveal: mini-chapter</strong></summary>

#### Goal and motivating question

Suppose that `tweets_path` points to `Tweets.csv`. The motivating question is:

> “How can we compute useful summaries without ever creating a full `tweets_df`?”

That question matters whenever files are large, or when your program behaves like a “live reader” that consumes data as it arrives.

#### Conceptual model

A **generator function** is a function that produces an iterator when called, using `yield` instead of returning a single value.

- **Definition:** A generator function contains `yield` and returns a generator object.
- **Intuition:** Each `yield` is like “hand the next item to the caller, then pause.”
- **Micro-example:** `def gen(): yield 1; yield 2`
- **Pitfall:** If you need to iterate twice, you must call the generator function again to obtain a fresh generator.

In this lab, your generator will yield row dictionaries with keys like `"airline_sentiment"` and `"text"`.

#### Core patterns

**Pattern 1: Reading CSV as an iterator of dict rows**

- **Definition:** `csv.DictReader(file_obj)` yields each row as a `dict`.
- **Intuition:** It converts “comma-separated text lines” into structured records.
- **Micro-example:** `for row in DictReader(f): print(row["text"])`
- **Pitfall:** CSV encoding issues can break reading; set `encoding="utf-8"` and handle errors.

We’ll implement `read_tweets_rows(tweets_path)`.

**Pattern 2: Generator composition (“pipeline”)**

- **Definition:** A generator can feed another generator without materializing intermediate lists.
- **Intuition:** Like a conveyor belt: extract → transform → filter → aggregate.
- **Micro-example:** `(x.strip() for x in lines if x)`
- **Pitfall:** Debugging is harder if you can’t “see” intermediate values; use `itertools.islice` to peek.

We’ll create `tweet_texts = (row[text_col] for row in rows)` and then filter to negative tweets.

**Pattern 3: One-pass aggregation**

- **Definition:** Maintain running totals instead of storing everything.
- **Intuition:** Summaries usually don’t require the full dataset.
- **Micro-example:** `counts[label] = counts.get(label, 0) + 1`
- **Pitfall:** Forgetting initialization leads to `KeyError`; `.get(..., 0)` avoids it.

We’ll compute `sentiment_counts_stream` in one pass.

#### Applied walkthrough (no answers)

1. Reuse `data_dir` logic to find `Tweets.csv`, then set `tweets_path`.
2. Write `read_tweets_rows(tweets_path)` that yields dictionaries row-by-row.
3. Build an iterator `rows = read_tweets_rows(tweets_path)` and peek at the first 2 rows.
4. Stream through rows once to compute counts for `airline_sentiment`.
5. Build a hashtag extractor generator over the `"text"` column, then compute top-k hashtags.

#### Common mistakes and debugging

- **“I only got one row!”** You might be returning instead of yielding.
- **“My generator is empty now.”** You consumed it already; call the generator function again.
- **“KeyError on a column name.”** Print `row.keys()` from one row to confirm header spelling.
- **“UnicodeDecodeError.”** Open the file with `encoding="utf-8"` and consider `errors="replace"`.

#### Summary + checklist

- [ ] Write a generator function `read_tweets_rows(...)` using `yield`.
- [ ] Explain why `rows` cannot be rewound (iterator exhaustion).
- [ ] Compose generators to extract/clean/filter tweet text.
- [ ] Compute `sentiment_counts_stream` in one pass without pandas.
- [ ] Use `itertools.islice` as a safe “peek” tool for streaming pipelines.

</details>

---

### Lab 2 Challenge 1: Build a CSV row generator

**Task (instructions only)**

1. Reuse your `data_dir` and `Tweets.csv` search pattern to create `tweets_path`.
2. Write a generator function `read_tweets_rows(csv_path)` that:
   - opens the file with `newline=""` and `encoding="utf-8"`
   - uses `csv.DictReader`
   - yields each `row` dictionary
3. Create `rows_gen = read_tweets_rows(tweets_path)`.
4. Print the keys of the first row and the first row’s `"airline_sentiment"` and `"text"` values (truncated to 80 chars).

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `import csv`
- `with open(csv_path, "r", newline="", encoding="utf-8") as f:`
- `reader = csv.DictReader(f)`
- `for row in reader: yield row`
- Peek: `import itertools; first = next(rows_gen)` or `islice`
- Gotcha: `next(rows_gen)` consumes one row; that’s okay if you mean it.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
from pathlib import Path
import csv

data_dir = r"./DATA"  # <-- change this

matches = list(Path(data_dir).rglob("Tweets.csv"))
if not matches:
    raise FileNotFoundError("Could not find Tweets.csv under data_dir.")
tweets_path = matches[0]

sentiment_col = "airline_sentiment"
text_col = "text"

def read_tweets_rows(csv_path):
    with open(csv_path, "r", newline="", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            yield row

rows_gen = read_tweets_rows(tweets_path)

first_row = next(rows_gen)
print("keys:", list(first_row.keys()))
print("sentiment:", first_row.get(sentiment_col))
print("text:", (first_row.get(text_col, "") or "")[:80])
```

</details>

---

### Lab 2 Challenge 2: One-pass sentiment counts (no pandas)

**Task (instructions only)**

1. Create a *fresh* generator: `rows_gen = read_tweets_rows(tweets_path)`.
2. Stream through the generator once and compute a dictionary `sentiment_counts_stream`:
   - keys are sentiment labels
   - values are counts
3. Print the dictionary and the total number of rows processed (`n_rows`).

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Recreate generator: `rows_gen = read_tweets_rows(...)`
- Counting pattern:
  - `counts = {}`
  - `label = row[sentiment_col]`
  - `counts[label] = counts.get(label, 0) + 1`
- `n_rows += 1`
- Gotcha: guard missing labels with `row.get(sentiment_col)`.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
rows_gen = read_tweets_rows(tweets_path)

sentiment_counts_stream = {}
n_rows = 0

for row in rows_gen:
    label = row.get(sentiment_col)
    if label is None:
        continue
    sentiment_counts_stream[label] = sentiment_counts_stream.get(label, 0) + 1
    n_rows += 1

print("sentiment_counts_stream:", sentiment_counts_stream)
print("n_rows:", n_rows)
```

</details>

---

### Lab 2 Challenge 3: Compose generators to extract hashtags

**Task (instructions only)**

1. Create a fresh `rows_gen`.
2. Build a generator `tweet_texts` that yields the `"text"` field as a string.
3. Build another generator `hashtags` that yields hashtags (tokens starting with `#`) from each tweet:
   - tokenize by whitespace
   - normalize to lowercase
   - strip punctuation at the ends (e.g., `"#delay,"` → `"#delay"`)
4. Convert only the first 25 hashtags into a list `sample_hashtags` and print them.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `tweet_texts = (row.get(text_col, "") or "" for row in rows_gen)`
- Tokenizing: `for tok in text.split(): ...`
- Cleaning punctuation: `tok.strip(".,!?;:\"'()[]{}")`
- A generator that yields many items per tweet often uses a nested `for` in a generator function.
- Peek: `itertools.islice(hashtags, 25)`
- Gotcha: A single generator expression can do nested loops, but readability matters.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
import itertools

rows_gen = read_tweets_rows(tweets_path)
tweet_texts = (str(row.get(text_col, "") or "") for row in rows_gen)

def extract_hashtags(text_iterable):
    for text in text_iterable:
        for tok in text.split():
            cleaned = tok.strip(".,!?;:\"'()[]{}").lower()
            if cleaned.startswith("#") and len(cleaned) > 1:
                yield cleaned

hashtags = extract_hashtags(tweet_texts)

sample_hashtags = list(itertools.islice(hashtags, 25))
print(sample_hashtags)
```

</details>

---

### Lab 2 Challenge 4: A reusable “top-k” function

**Task (instructions only)**

1. Write a function `top_k(items_iterable, k=10)` that returns a list of `(item, count)` pairs in descending count order.
2. Recreate the pipeline from Challenge 3 to produce `hashtags` again.
3. Use `top_k(hashtags, k=10)` to compute `top10_hashtags`.
4. Print the results neatly.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Counting dictionary: `counts[item] = counts.get(item, 0) + 1`
- Sorting dictionary items:
  - `sorted(counts.items(), key=lambda kv: kv[1], reverse=True)`
- Return slice: `[:k]`
- Gotcha: if you try to reuse `hashtags` after it’s consumed, you’ll get no items; rebuild it.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
def top_k(items_iterable, k=10):
    counts = {}
    for item in items_iterable:
        counts[item] = counts.get(item, 0) + 1
    return sorted(counts.items(), key=lambda kv: kv[1], reverse=True)[:k]

# Rebuild the pipeline
rows_gen = read_tweets_rows(tweets_path)
tweet_texts = (str(row.get(text_col, "") or "") for row in rows_gen)
hashtags = extract_hashtags(tweet_texts)

top10_hashtags = top_k(hashtags, k=10)

print("Top 10 hashtags:")
for tag, cnt in top10_hashtags:
    print(f"{tag:20s} {cnt}")
```

</details>

---

### Lab 2 Challenge 5: Streaming diagnostics and “early stop”

**Task (instructions only)**

1. Write a function `first_n_matching(rows_iterable, predicate, n=5)` that yields the first `n` rows satisfying `predicate(row)`.
2. Define a predicate function `is_negative_about_delay(row)` using:
   - sentiment is `"negative"` (from `sentiment_col`)
   - tweet text contains the substring `"delay"` (case-insensitive)
3. Create `rows_gen = read_tweets_rows(tweets_path)`, then create `matches = first_n_matching(rows_gen, is_negative_about_delay, n=5)`.
4. Print the 5 matching tweet texts (truncated).

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Generator function that yields early:
  - keep `found = 0`
  - `if predicate(row): yield row; found += 1`
  - `if found >= n: break`
- Predicate:
  - `txt = (row.get(text_col, "") or "").lower()`
  - `row.get(sentiment_col) == "negative" and "delay" in txt`
- Gotcha: this is “streaming”: it stops reading once it finds enough matches.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
def first_n_matching(rows_iterable, predicate, n=5):
    found = 0
    for row in rows_iterable:
        if predicate(row):
            yield row
            found += 1
            if found >= n:
                break

def is_negative_about_delay(row):
    label = row.get(sentiment_col)
    txt = (row.get(text_col, "") or "").lower()
    return (label == "negative") and ("delay" in txt)

rows_gen = read_tweets_rows(tweets_path)
matches = first_n_matching(rows_gen, is_negative_about_delay, n=5)

print("First 5 negative tweets mentioning 'delay':")
for row in matches:
    txt = (row.get(text_col, "") or "")
    print("-", txt[:120])
```

</details>

---

## Lab 3 (Hard): Chunked Analytics on World Development Indicators

**Dataset download (Kaggle):** https://www.kaggle.com/datasets/utkarshx27/world-development-indicators-dataset

### Lab 3 Introduction

You will work with a **World Development Indicators** dataset that is wide by year: each row is a country + indicator, and the columns include many year fields (e.g., `2000 [YR2000]`, `2001 [YR2001]`, …). After unzipping, you will locate the CSV file in your local directory, then process it in **chunks**.

Your objective is to practice the full “case study mindset”:

- Treat a large CSV as an iterable of DataFrames using `pd.read_csv(..., chunksize=...)`.
- Filter early (per chunk) to avoid unnecessary work.
- Reshape “wide years” into a long format suitable for analysis.
- Wrap repeated analysis into reusable functions.

---

### Lab 3 What you need to know

<details><summary><strong>Click to reveal: mini-chapter</strong></summary>

#### Goal and motivating question

Suppose that your unzipped directory contains a WDI CSV and you want to answer:

> “For a chosen `series_code_target` and `country_code_target`, how has the indicator changed over time—without loading the entire file into memory?”

This is the data-science version of the iterator question: you want to keep memory stable while still doing real analysis.

#### Conceptual model

`pd.read_csv(..., chunksize=N)` returns an **iterable** that yields **DataFrame chunks**. Each chunk is like a “batch” in a stream.

- **Definition:** `for chunk in pd.read_csv(path, chunksize=50000): ...`
- **Intuition:** You are reading a big CSV as a sequence of smaller DataFrames.
- **Micro-example:** Sum a numeric column by adding `chunk["x"].sum()` each iteration.
- **Pitfall:** If you forget to filter inside the loop, you still do huge work (and you may still run out of memory later).

In this lab, you will filter by columns like `Series Code` and `Country Code` inside the chunk loop.

#### Core patterns

**Pattern 1: “Find the year columns” programmatically**

- **Definition:** Your year columns follow a pattern like `"2000 [YR2000]"`.
- **Intuition:** Don’t hardcode; detect them from `chunk.columns`.
- **Micro-example:** `[c for c in cols if c.endswith("]") and "YR" in c]`
- **Pitfall:** Matching too broadly may include non-year columns; verify by printing a few matches.

We’ll build `year_cols` once from the header.

**Pattern 2: Reshaping wide years to long**

- **Definition:** `melt` converts many year columns into two columns: `year` and `value`.
- **Intuition:** Long format is the “tidy” shape where each row is one observation.
- **Micro-example:** `df.melt(id_vars=[...], value_vars=year_cols, var_name="year", value_name="value")`
- **Pitfall:** The “year” values are strings like `"2000 [YR2000]"`; you must parse out the numeric year.

We’ll create `year_int` by slicing/parsing the first 4 characters.

**Pattern 3: Chunked filtering + accumulation**

- **Definition:** Keep a list of per-chunk results, then concatenate.
- **Intuition:** Each chunk produces a small answer; you stitch answers at the end.
- **Micro-example:** `pieces.append(filtered_long); result = pd.concat(pieces, ignore_index=True)`
- **Pitfall:** If you append whole chunks, you lose the memory advantage. Append only filtered results.

We’ll store only the indicator/country rows we care about.

**Pattern 4: Generalizing with functions**

- **Definition:** A function packages a repeated chunked operation behind parameters.
- **Intuition:** Changing `country_code_target` should not require rewriting the whole loop.
- **Micro-example:** `def country_trend(csv_path, series_code, country_code, chunksize=...): ...`
- **Pitfall:** Returning inconsistent schemas across calls makes downstream work painful; enforce column names.

We’ll return a consistent DataFrame with columns: `country_code`, `series_code`, `year`, `value`.

#### Applied walkthrough (no answers)

1. Locate the WDI CSV under `data_dir` using `rglob("*.csv")` and choose the most plausible file (largest, or the one whose header contains `Series Code`).
2. Read one small sample to identify the schema and year columns.
3. Iterate in chunks. For each `chunk`:
   - filter to `Series Code == series_code_target`
   - optionally filter to `Country Code == country_code_target`
   - reshape with `melt`
4. Concatenate filtered pieces, parse `year`, convert `value` to numeric, and sort by year.
5. Wrap this pattern into a function so you can repeat it for different countries and indicators.

#### Common mistakes and debugging

- **“My year parsing failed.”** Print `year_cols[:5]` and confirm the first 4 characters are digits.
- **“Everything is NaN.”** Many WDI cells are missing; use `pd.to_numeric(..., errors="coerce")` and drop NaNs.
- **“My chunks are too small/too big.”** Adjust `chunksize` to trade speed for memory.
- **“I filtered after concatenation.”** Filter inside the loop; that’s the point.

#### Summary + checklist

- [ ] Use `pd.read_csv(..., chunksize=...)` as an iterator of DataFrames.
- [ ] Detect year columns programmatically (`year_cols`).
- [ ] Reshape wide → long using `melt`, then parse `year`.
- [ ] Filter within each chunk and accumulate only the needed rows.
- [ ] Implement a reusable `country_trend(...)` function.

</details>

---

### Lab 3 Challenge 1: Locate the WDI CSV and inspect the schema

**Task (instructions only)**

1. Set `data_dir` to your unzipped WDI folder.
2. Locate candidate CSV files under `data_dir`.
3. Choose `wdi_path` as the first CSV whose header contains both:
   - `"Country Code"`
   - `"Series Code"`
4. Load a small sample (`nrows=5`) into `wdi_sample`.
5. Print:
   - `wdi_path`
   - `wdi_sample.columns.tolist()[:12]`
   - the first row transposed (`wdi_sample.iloc[0].T`) so you can see how year columns look.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- `Path(data_dir).rglob("*.csv")`
- Read only the header: `pd.read_csv(path, nrows=0)`
- Membership test: `"Series Code" in df.columns`
- Sample read: `pd.read_csv(wdi_path, nrows=5)`
- Gotcha: There may be multiple CSVs; confirm by checking the columns.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
from pathlib import Path
import pandas as pd

data_dir = r"./WDI_DATA"  # <-- change this

csv_candidates = list(Path(data_dir).rglob("*.csv"))
if not csv_candidates:
    raise FileNotFoundError("No CSV files found under data_dir. Check your unzip location.")

wdi_path = None
for p in csv_candidates:
    try:
        header = pd.read_csv(p, nrows=0)
    except Exception:
        continue
    cols = set(header.columns.tolist())
    if ("Country Code" in cols) and ("Series Code" in cols):
        wdi_path = p
        break

if wdi_path is None:
    raise FileNotFoundError("Could not find a WDI-like CSV with 'Country Code' and 'Series Code' columns.")

wdi_sample = pd.read_csv(wdi_path, nrows=5)

print("wdi_path:", wdi_path)
print("first 12 columns:", wdi_sample.columns.tolist()[:12])
print("\nFirst row (transposed):")
print(wdi_sample.iloc[0].T)
```

</details>

---

### Lab 3 Challenge 2: Filter an indicator in chunks and reshape years

**Task (instructions only)**

1. Set:
   - `series_code_target = "SP.POP.TOTL"` (total population) **or** pick another `"Series Code"` you see in the data.
   - `country_code_target = "USA"` (or another 3-letter code present in the data).
2. Read the CSV in chunks using `chunksize=20000`.
3. Determine `year_cols` programmatically from the header (columns that start with a 4-digit year).
4. In each chunk:
   - filter to the target series and country
   - use `melt` to create `wdi_long_piece` with columns:
     - `"Country Code"`, `"Series Code"`, `"year"`, `"value"`
5. Concatenate all pieces into `wdi_long`.
6. Parse `year` into an integer `year_int` and convert `value` to numeric.
7. Sort by `year_int` and print the first/last 5 rows.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Chunk iterator: `for chunk in pd.read_csv(wdi_path, chunksize=20000): ...`
- Year columns: `[c for c in header_cols if c[:4].isdigit()]`
- Filtering: `chunk[(chunk["Series Code"]==series_code_target) & (chunk["Country Code"]==country_code_target)]`
- Melt:
  - `df.melt(id_vars=["Country Code","Series Code"], value_vars=year_cols, var_name="year", value_name="value")`
- Parse year: `df["year_int"] = df["year"].str.slice(0, 4).astype(int)`
- Numeric: `pd.to_numeric(df["value"], errors="coerce")`
- Gotcha: Some files may use slightly different capitalization/spaces; adjust column strings if needed.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
import pandas as pd

series_code_target = "SP.POP.TOTL"
country_code_target = "USA"

# Detect year columns from the header
header = pd.read_csv(wdi_path, nrows=0)
header_cols = header.columns.tolist()
year_cols = [c for c in header_cols if len(c) >= 4 and c[:4].isdigit()]

pieces = []

for chunk in pd.read_csv(wdi_path, chunksize=20000):
    mask = (chunk["Series Code"] == series_code_target) & (chunk["Country Code"] == country_code_target)
    filtered = chunk.loc[mask, ["Country Code", "Series Code"] + year_cols]
    if filtered.empty:
        continue

    wdi_long_piece = filtered.melt(
        id_vars=["Country Code", "Series Code"],
        value_vars=year_cols,
        var_name="year",
        value_name="value",
    )
    pieces.append(wdi_long_piece)

if not pieces:
    raise ValueError("No rows matched your series_code_target + country_code_target. Try different codes.")

wdi_long = pd.concat(pieces, ignore_index=True)

wdi_long["year_int"] = wdi_long["year"].astype(str).str.slice(0, 4).astype(int)
wdi_long["value"] = pd.to_numeric(wdi_long["value"], errors="coerce")
wdi_long = wdi_long.dropna(subset=["value"]).sort_values("year_int")

print("first 5:")
print(wdi_long.head(5))
print("\nlast 5:")
print(wdi_long.tail(5))
```

</details>

---

### Lab 3 Challenge 3: Build a chunked “country trend” function

**Task (instructions only)**

1. Write a function `country_trend(wdi_path, series_code, country_code, chunksize=20000)` that returns a DataFrame with:
   - `country_code`, `series_code`, `year`, `value`
2. Inside the function:
   - detect `year_cols` from the header
   - iterate in chunks
   - filter inside the loop
   - melt to long format
   - parse year and numeric values
3. Call the function twice with two different `country_code` values and store:
   - `trend_usa`
   - `trend_can` (or another country)
4. Print the last 3 rows of each, so you can compare “recent” values.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Function skeleton:
  - `def country_trend(wdi_path, series_code, country_code, chunksize=20000):`
- Return consistent columns: rename to `country_code`, `series_code`, `year`, `value`
- Concatenate pieces: `pd.concat(...)`
- Gotcha: be disciplined about column names so downstream code is predictable.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
def country_trend(wdi_path, series_code, country_code, chunksize=20000):
    header = pd.read_csv(wdi_path, nrows=0)
    year_cols = [c for c in header.columns if len(c) >= 4 and str(c)[:4].isdigit()]

    pieces = []
    for chunk in pd.read_csv(wdi_path, chunksize=chunksize):
        mask = (chunk["Series Code"] == series_code) & (chunk["Country Code"] == country_code)
        filtered = chunk.loc[mask, ["Country Code", "Series Code"] + year_cols]
        if filtered.empty:
            continue

        long_piece = filtered.melt(
            id_vars=["Country Code", "Series Code"],
            value_vars=year_cols,
            var_name="year",
            value_name="value",
        )
        pieces.append(long_piece)

    if not pieces:
        return pd.DataFrame(columns=["country_code", "series_code", "year", "value"])

    out = pd.concat(pieces, ignore_index=True)
    out["year"] = out["year"].astype(str).str.slice(0, 4).astype(int)
    out["value"] = pd.to_numeric(out["value"], errors="coerce")
    out = out.dropna(subset=["value"]).sort_values("year")

    out = out.rename(columns={"Country Code": "country_code", "Series Code": "series_code"})
    out = out[["country_code", "series_code", "year", "value"]]
    return out

trend_usa = country_trend(wdi_path, series_code_target, "USA")
trend_can = country_trend(wdi_path, series_code_target, "CAN")

print("USA last 3:")
print(trend_usa.tail(3))
print("\nCAN last 3:")
print(trend_can.tail(3))
```

</details>

---

### Lab 3 Challenge 4: Compute a cross-country ranking for one year

**Task (instructions only)**

1. Choose a year `target_year = 2020` (or any year present in your file’s year columns).
2. Stream the CSV in chunks and extract values for:
   - `Series Code == series_code_target`
   - for *all* countries (do not filter by country)
3. Reshape to long and keep only rows where `year == target_year`.
4. Compute the top 10 countries by value and store as `top10_countries`.
5. Print a neat table of:
   - `Country Code`, `value`

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Filter by series early, but not by country
- After melt, filter by year: `df[df["year"] == target_year]`
- Sorting: `sort_values("value", ascending=False)`
- Top-k: `head(10)`
- Gotcha: “World” aggregates or special codes may appear; you may optionally exclude `Country Code == "world"` if present.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
target_year = 2020

header = pd.read_csv(wdi_path, nrows=0)
year_cols = [c for c in header.columns if len(c) >= 4 and str(c)[:4].isdigit()]

pieces = []

for chunk in pd.read_csv(wdi_path, chunksize=20000):
    filtered = chunk.loc[chunk["Series Code"] == series_code_target, ["Country Code", "Series Code"] + year_cols]
    if filtered.empty:
        continue

    long_piece = filtered.melt(
        id_vars=["Country Code", "Series Code"],
        value_vars=year_cols,
        var_name="year",
        value_name="value",
    )
    long_piece["year"] = long_piece["year"].astype(str).str.slice(0, 4).astype(int)
    long_piece["value"] = pd.to_numeric(long_piece["value"], errors="coerce")
    long_piece = long_piece.dropna(subset=["value"])

    year_slice = long_piece.loc[long_piece["year"] == target_year, ["Country Code", "value"]]
    if not year_slice.empty:
        pieces.append(year_slice)

if not pieces:
    raise ValueError("No data found for target_year. Try another year that exists in your dataset.")

year_all = pd.concat(pieces, ignore_index=True)

# Optional: remove "world" aggregate if present
year_all = year_all[year_all["Country Code"].astype(str).str.lower() != "world"]

top10_countries = year_all.sort_values("value", ascending=False).head(10)

print("Top 10 countries by", series_code_target, "in", target_year)
print(top10_countries.to_string(index=False))
```

</details>

---

### Lab 3 Challenge 5: A generator pipeline for multi-indicator extraction

**Task (instructions only)**

1. Create a list `series_codes = ["SP.POP.TOTL", "EN.ATM.CO2E.PC"]` (or choose two codes that exist in your file).
2. Write a generator function `iter_indicator_long(wdi_path, series_codes, chunksize=20000)` that yields **long-format** DataFrames for just those codes, chunk by chunk:
   - Each yielded piece must have columns:
     - `country_code`, `series_code`, `year`, `value`
3. Use the generator to build a single DataFrame `two_indicators_long` by concatenating yielded pieces.
4. For each `series_code` in `series_codes`, compute:
   - the number of non-missing observations
   - the most recent year observed
5. Print a small summary table.

<details><summary><strong>Hints (functions + syntax)</strong></summary>

- Membership filtering: `chunk[chunk["Series Code"].isin(series_codes)]`
- Yield inside loop:
  - `yield out_piece`
- After concatenation:
  - `groupby("series_code")["value"].count()`
  - `groupby("series_code")["year"].max()`
- Gotcha: keep yields “small”: filter before melt, then melt only needed rows.
</details>

<details><summary><strong>Click to reveal solution</strong></summary>

```python
series_codes = ["SP.POP.TOTL", "EN.ATM.CO2E.PC"]

def iter_indicator_long(wdi_path, series_codes, chunksize=20000):
    header = pd.read_csv(wdi_path, nrows=0)
    year_cols = [c for c in header.columns if len(c) >= 4 and str(c)[:4].isdigit()]

    for chunk in pd.read_csv(wdi_path, chunksize=chunksize):
        filtered = chunk.loc[chunk["Series Code"].isin(series_codes), ["Country Code", "Series Code"] + year_cols]
        if filtered.empty:
            continue

        long_piece = filtered.melt(
            id_vars=["Country Code", "Series Code"],
            value_vars=year_cols,
            var_name="year",
            value_name="value",
        )

        long_piece["year"] = long_piece["year"].astype(str).str.slice(0, 4).astype(int)
        long_piece["value"] = pd.to_numeric(long_piece["value"], errors="coerce")
        long_piece = long_piece.dropna(subset=["value"])

        out = long_piece.rename(columns={"Country Code": "country_code", "Series Code": "series_code"})
        out = out[["country_code", "series_code", "year", "value"]]
        yield out

two_indicators_long = pd.concat(iter_indicator_long(wdi_path, series_codes, chunksize=20000), ignore_index=True)

summary = (
    two_indicators_long
    .groupby("series_code")
    .agg(
        n_obs=("value", "count"),
        most_recent_year=("year", "max"),
    )
    .reset_index()
)

print(summary.to_string(index=False))
```

</details>
