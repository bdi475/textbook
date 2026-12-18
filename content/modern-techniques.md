# Modern Analytics Techniques

Traditional business analytics was all about looking backward. We'd pull up dashboards and reports to figure out what happened last quarter-sales numbers, website traffic, customer behavior. Essentially, we were historians of our own businesses.

But AI and Machine Learning have changed the game. Instead of just describing the past, we're now building models that actually predict the future ("What's likely to happen next?") and recommend actions ("Here's what you should do about it").

Two things made this possible: we suddenly have access to massive amounts of data, and researchers have built incredibly powerful models that we can use right out of the box. The most visible example is the rise of large language models (LLMs) and generative AI assistants since 2022, but the same ideas power many smaller, specialized models that analysts use every day.

:::{note} Python and package versions used in this chapter
The code examples and printed outputs in this chapter were produced with Python 3.15.3, `transformers` 5.27.1, `torch` 2.16.0, `vaderSentiment` 3.3.2, `pandas` 3.1.2, and `networkx` 3.7. If you use different versions, some outputs (especially model scores) may differ slightly.
:::

## 🤗 Transfer Learning & Hugging Face

Here's the old problem: if you wanted to build an AI model that could, say, analyze customer reviews, you needed millions of labeled examples and weeks of training on expensive GPUs. Most companies just couldn't do it.

Now, you can reuse or adapt a model that someone else has already trained on a huge dataset. This is called **Transfer Learning**.

Instead of training a model from scratch (which requires lots of data and time), transfer learning leverages knowledge learned from a source task and applies it to a target task.

- **Source Task**: a large, general problem (e.g., image classification on ImageNet).
- **Target Task**: a smaller or more specific problem (e.g., detecting cracks in bridge images).

The assumption is that the model's learned features - such as shapes, edges, or language patterns - are general enough to help with the new task.

The idea is brilliant in its simplicity. First, someone trains a massive model on basically the entire internet - Wikipedia, books, news articles, everything. Through this process, the model learns how language actually works: grammar, context, reasoning, even some common sense. Then, you take that pre-trained model and fine-tune it on your specific problem using just a tiny dataset - maybe 1,000 customer emails instead of millions. The model transfers all that general knowledge to your narrow use case.

**Hugging Face** is what made this accessible to everyone. Think of it as the GitHub of machine learning.

### 💡 Example Applications of Transfer Learning

| Domain                                | Pretrained Model                  | Target Task                             |
| ------------------------------------- | --------------------------------- | --------------------------------------- |
| **Computer Vision**                   | ResNet or VGG trained on ImageNet | Detect product defects, medical imaging |
| **Natural Language Processing (NLP)** | BERT, GPT, or RoBERTa             | Sentiment analysis, chatbots            |
| **Speech Recognition**                | Wav2Vec, Whisper                  | Transcribe calls, detect emotions       |
| **Finance/Analytics**                 | Pretrained time-series models (e.g., Chronos, TimesFM) | Forecast sales and demand, detect anomalies |

### 🏢 What is Hugging Face?

[Hugging Face](https://huggingface.co/) is a company that has built a massive open-source community around sharing ML models and datasets. They've built the infrastructure that makes cutting-edge ML models available to anyone who can write a few lines of Python.

![Hugging Face Logo](images/modern-techniques/huggingface-logo.png)

&nbsp;

Here's what they provide:

1.  **The Model Hub:** Millions of pre-trained models (roughly 3 million public models as of 2026) that you can just download and use. Google, Meta, and thousands of researchers share their models here. Need sentiment analysis? Text summarization? Image classification? There's a model for that.
2.  **The `transformers` Library:** A Python library that handles all the messy details. You can download and run any model from the Hub with surprisingly little code.
3.  **The `pipeline` API:** This is the easiest entry point. A `pipeline` wraps up a pre-trained model and all the pre-processing steps into one simple function you can call.

### 🚀 How to Use a Hugging Face Pipeline

Using a state-of-the-art AI model is easy. First, install the library along with PyTorch, the deep learning framework it runs on: `pip install transformers torch`. (Starting with version 5, the `transformers` library supports PyTorch only.)

Then, you can set up a pipeline for a specific task in just a few lines of code. Here's an example of sentiment analysis:

```python
from transformers import pipeline

# 1. Initialize the pipeline for a specific task and model
# The first time you run this, it'll download the model (takes a minute)
classifier = pipeline(
    "sentiment-analysis",
    model="distilbert/distilbert-base-uncased-finetuned-sst-2-english",
)

# 2. Now just use it like a function
review = "The product is amazing, but the shipping was too slow."
result = classifier(review)

print(result)
# Output: [{'label': 'NEGATIVE', 'score': 0.998...}]
```

Notice that the model gives only **one overall label** for the whole review. This review praises the product but complains about the shipping, and the model decided that the complaint outweighs the praise. If you need separate sentiment for each aspect of a review (product vs. shipping), you need a different approach, such as splitting the review into sentences or using an LLM (see below).

:::{tip} Always specify the model
If you call `pipeline("sentiment-analysis")` without a `model` argument, Hugging Face picks a default model and prints a warning that this is not recommended. Naming the model explicitly makes your results reproducible, because everyone who runs your code uses the same model.
:::

---

## 😊 Sentiment Analysis

Sentiment analysis is used to figure out the emotional tone behind a piece of text. Is it positive, negative, or neutral? This is useful for understanding customer feedback, social media posts, reviews, and more.

In the old days, sentiment analysis was often done using lexicon-based approaches, where each word had a predefined sentiment score. For example, VADER (Valence Aware Dictionary and sEntiment Reasoner) is a classic example of a lexicon-based and rule-based model attuned for short social media texts. Loughran-McDonald is another lexicon specifically designed for financial documents. Lexicon-based methods rely on predefined lists of words with associated sentiment scores, which is why they can struggle with context and nuance.

Modern techniques use contextual models that understand the meaning of entire sentences.

### 📖 The "Old" Way: Lexicon-Based (VADER)

**VADER** (Valence Aware Dictionary and sEntiment Reasoner) is a classic example of a lexicon-based and rule-based model.

### ⚙️ How VADER Works

**Lexicon (Dictionary):** At its core, VADER uses a large, human-validated dictionary that maps words, emoticons, and slang to a sentiment score (from -4 to +4).

- `"good"`: +1.9
- `"bad"`: -2.5
- `":)"`: +2.0
- `"sucks"`: -1.5

**Rules:** VADER then adjusts these scores using simple rules. For example, "not good" flips the sign, "very good" boosts the score, and writing in ALL CAPS or adding exclamation marks increases the intensity.

Finally, it sums up the adjusted scores, normalizes them, and gives you a `compound` score from -1 (most negative) to +1 (most positive).

**✅ Pros of Rule-based Models:**

- **Extremely Fast:** It's just dictionary lookups and simple math.
- **Transparent:** You can easily see _why_ a sentence was scored a certain way.
- **Great for Social Media:** It was specifically designed to understand the informal language of tweets and reviews, including slang, emojis, and capitalization.

**❌ Cons of Rule-based Models:**

- **No Real Context:** It doesn't understand the _meaning_ of a sentence. It only understands the scores of the words in it.
- **Fails on Nuance:** It can't handle sarcasm or complex sentence structures.
- **Domain-Specific:** It performs poorly in specialized domains (like finance or medicine) where a word like "exposure" or "positive" has a different meaning.

### 🤖 The "New" Way: Contextual Models (Hugging Face)

Modern sentiment analysis uses Transformer models (like BERT, RoBERTa, or DistilBERT), which are made accessible through Hugging Face. These are contextual models.

### 🔧 How Hugging Face Models Work

1.  **Pre-training:** These are large neural networks (from tens of millions to billions of parameters; DistilBERT, the model used below, has about 66 million) that are "pre-trained" by reading huge amounts of text, such as books and web pages.

2.  **Understanding Context:** During this training, they don't just memorize words; they learn the relationships between words. This is the key difference. The model learns that the word "sick" means something different in "I am _sick_" versus "That was a _sick_ guitar solo."

3.  **Fine-Tuning:** The giant, pre-trained model is then "fine-tuned" on a specific task, such as sentiment analysis. It learns to associate its deep understanding of language with specific outputs (like "POSITIVE" or "NEGATIVE").

4.  **Inference (The Pipeline):** The Hugging Face `pipeline` function handles all the complexity for you. It takes your raw text, passes it to the model, and translates the model's complex output into a simple label.

**✅ Pros of Contextual Models:**

- **State-of-the-Art Accuracy:** They are far more accurate because they understand the _meaning and context_ of the entire sentence.
- **Handles Nuance:** They are generally better at understanding context, complex negation, and domain-specific language (although, as you'll see below, they are far from perfect).
- **Flexible:** You can choose from thousands of models, including models fine-tuned for specific domains (e.g., `twitter-roberta-base-sentiment` or models for financial news).

**❌ Cons of Contextual Models:**

- **Slower:** They require significantly more computation (often needing a GPU for high-speed use).
- **"Black Box":** It's very difficult to know _exactly_ why the model made a specific decision.
- **Larger:** The model files are often hundreds of megabytes or gigabytes, while VADER is tiny.

### ⚖️ Comparing the Two Approaches

```python
import pandas as pd
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer
from transformers import pipeline

# Setup VADER
vader_analyzer = SentimentIntensityAnalyzer()

def get_vader_score(text):
    return vader_analyzer.polarity_scores(text)['compound']

# Setup Hugging Face
# This downloads a model fine-tuned for sentiment analysis
# (DistilBERT fine-tuned on movie reviews: small and fast)
hf_pipeline = pipeline(
    "sentiment-analysis",
    model="distilbert/distilbert-base-uncased-finetuned-sst-2-english",
)

def get_hf_score(text):
    # The pipeline returns a list of dictionaries
    # e.g., [{'label': 'NEGATIVE', 'score': 0.999}]
    result = hf_pipeline(text)[0]
    # Make negative predictions negative and positive predictions positive
    if result['label'] == 'NEGATIVE':
        return -result['score']
    else:
        return result['score']

# Create test sentences
sentences = [
    "I love this product, it's amazing!",                # 1. Easy Positive
    "This is the worst customer service ever.",         # 2. Easy Negative
    "My flight was delayed 3 hours. Just great.",       # 3. Sarcasm
    "This new feature is sick!",                        # 4. Contextual Slang
    "The movie wasn't bad, actually."                   # 5. Complex Negation
]

#  Compare as a table
data = {
    "Sentence": sentences,
    "VADER Score": [get_vader_score(s) for s in sentences],
    "HuggingFace Score": [get_hf_score(s) for s in sentences]
}
df = pd.DataFrame(data)
print(df)
```

| Sentence                                   | VADER Score | HuggingFace Score |
| ------------------------------------------ | ----------- | ----------------- |
| I love this product, it's amazing!         | 0.8516      | 0.999886          |
| This is the worst customer service ever.   | -0.6249     | -0.999784         |
| My flight was delayed 3 hours. Just great. | 0.4939      | 0.999160          |
| This new feature is sick!                  | -0.5562     | -0.999554         |
| The movie wasn't bad, actually.            | 0.4310      | 0.980462          |

Look closely at the results. Both models handle the easy sentences and the negation in sentence 5. However, **both models get the sarcastic sentence (3) and the slang sentence (4) wrong**: they rate the delayed flight as positive and the "sick" new feature as negative. The Hugging Face model is also extremely confident (scores close to ±1) even when it is wrong. This small model was fine-tuned on movie reviews, so it has rarely seen this kind of language.

:::{important} Prefer contextual models, but always validate

Modern contextual models usually outperform rule-based models like VADER on real-world text, and they are the better default choice. But no model is perfect. Sarcasm and slang remain hard, and a model's confidence score does not tell you whether it is correct.

Before you rely on any sentiment model, manually label a sample of your own data (say, 100 reviews) and check how often the model agrees with you. If a small model struggles, try a model fine-tuned on text similar to yours (e.g., social media posts or financial news) or a large language model.

:::

---

## 🎯 Zero-Shot Text Classification

This is one of those techniques that feels like magic when you first use it. You can classify text into _your own custom categories_ without training anything or labeling a single example.

Here's how it works: The model already understands language deeply enough that it can compare your text to each of your categories and figure out which one matches best. No training data required.

**Example:** Let's say you're getting flooded with customer support tickets and want to automatically route them. Here's how you'd do it:

```python
from transformers import pipeline

# Set up the zero-shot classifier
zero_shot_classifier = pipeline(
    "zero-shot-classification", model="facebook/bart-large-mnli"
)

ticket = "My monthly subscription bill is wrong, I was overcharged."
my_categories = ["Billing Inquiry", "Technical Support", "Sales Lead", "Spam"]

result = zero_shot_classifier(ticket, my_categories)

print(result)
# Output:
# {
#  'sequence': 'My monthly subscription bill is wrong, I was overcharged.',
#  'labels': ['Billing Inquiry', 'Sales Lead', 'Technical Support', 'Spam'],
#  'scores': [0.73..., 0.13..., 0.07..., 0.06...]
# }
```

The labels are sorted from most to least likely, so the model correctly picked "Billing Inquiry". No training, no labeled data. You just tell it what categories you care about. (As always, check the results on a sample of real tickets before you automate anything.)

---

## 🏷️ Named Entity Recognition (NER)

NER is all about pulling structured information out of messy text. The model scans through text and automatically identifies things like people's names, companies, locations, dates, and other key entities. This is incredibly useful for automating data entry or extracting information from documents.

**Example:** Parse a news snippet to find all the companies mentioned:

```python
from transformers import pipeline

ner_pipeline = pipeline(
    "ner",
    model="dbmdz/bert-large-cased-finetuned-conll03-english",
    aggregation_strategy="simple",  # combine word pieces into whole entities
)
text = "Tim Cook announced at the Apple conference that Microsoft will be a key partner."

results = ner_pipeline(text)

print(results)
# Output:
# [
#  {'entity_group': 'PER', 'score': np.float32(0.99...), 'word': 'Tim Cook', ...},
#  {'entity_group': 'ORG', 'score': np.float32(0.89...), 'word': 'Apple', ...},
#  {'entity_group': 'ORG', 'score': np.float32(0.99...), 'word': 'Microsoft', ...}
# ]
```

It found Tim Cook (a person) and both Apple and Microsoft (organizations). (The scores are NumPy numbers, which is why they print as `np.float32(...)`; you can use them like regular floats.) You could use this to automatically extract company mentions from thousands of news articles or customer feedback.

---

## 📊 Modern Topic Modeling

Let's say you just collected 5,000 open-ended survey responses and your boss asks, "So what are customers actually talking about?" You could read through all of them (good luck), or you could use topic modeling to automatically discover the main themes.

Traditionally, topic modeling relied on statistical methods like LDA (Latent Dirichlet Allocation) or NMF (Non-Negative Matrix Factorization). These methods look for patterns in word co-occurrences but often produce topics that are hard to interpret.

Modern tools like **BERTopic** use the same transformer models we've been discussing. Unlike older statistical methods, these actually understand what words _mean_, so you get much more coherent and useful topics.

**Example:** Analyze survey responses using BERTopic (install with `pip install bertopic`):

```python
from bertopic import BERTopic
import pandas as pd

# Load thousands of open-ended responses from a CSV file
df = pd.read_csv("survey_responses.csv")
docs = df["open_ended_response"].dropna().tolist()

# Each response looks something like this:
# "The checkout process was very confusing."
# "Why is shipping so expensive? It costs more than the product."
# "The website is hard to navigate and I got lost."

# Set up BERTopic (it uses Hugging Face models behind the scenes!)
topic_model = BERTopic()

# Analyze the documents
topics, probabilities = topic_model.fit_transform(docs)

# See what topics it found
print(topic_model.get_topic_info())
# You'll see something like:
#   Topic  Count  Name
#   -1     ...    -1_the_and_to_it    <- outliers that didn't fit any topic
#    0     ...    0_shipping_cost_free_expensive
#    1     ...    1_website_navigate_find_page
```

BERTopic can separate themes like "shipping cost complaints" from "website navigation issues" without you defining the topics in advance. Topic `-1` collects outlier responses that don't fit any topic well.

:::{note} Topic modeling needs enough data
BERTopic groups similar documents into clusters, so it needs a reasonably large collection of documents (hundreds or more) to find meaningful topics. With only a handful of documents, it will either fail with an error or put every document into the outlier topic.
:::

---

## 💬 Large Language Models (LLMs) and Generative AI

Large language models (LLMs) are the technology behind AI assistants such as ChatGPT, Claude, and Gemini. They are built on the same transformer architecture as the Hugging Face models above, but they are much larger and are trained to follow instructions written in plain language (called _prompts_). Many open-weight LLMs are also available on the Hugging Face Hub.

Because you can describe a task in plain language, a single LLM can perform many of the tasks in this chapter (sentiment analysis, zero-shot classification, entity extraction, and summarizing themes) without a separate model for each task. For example, a prompt for classifying support tickets might look like this:

```text
Classify the customer support ticket below into exactly one of these
categories: Billing Inquiry, Technical Support, Sales Lead, Spam.
Respond with the category name only.

Ticket: "My monthly subscription bill is wrong, I was overcharged."
```

### 💼 How Analysts Use LLMs

- **Working with text data:** Classifying, extracting fields from, or summarizing thousands of reviews, survey responses, or support tickets through an API.
- **Writing and explaining code:** Drafting pandas, SQL, or plotting code, explaining error messages, and translating a business question into a SQL query.
- **Exploring and communicating results:** Many BI tools and spreadsheets now include AI assistants that answer questions about a dataset or draft a summary of a dashboard.

### ⚠️ Limitations and Responsible Use

- **Hallucinations:** LLMs can produce confident, fluent answers that are wrong, including made-up numbers, columns, or citations. Always verify outputs, and run and check any code an LLM writes for you.
- **Data privacy:** Text you send to an AI service may leave your organization. Never paste confidential, personal, or proprietary data into an AI tool unless your organization (or university) has approved that tool for that kind of data.
- **Reproducibility and cost:** The same prompt can produce different answers on different runs, and models are updated or retired over time. API calls also cost money, which adds up across millions of rows. For large, repetitive tasks, a small specialized model (like the Hugging Face pipelines above) may be cheaper, faster, and more consistent.
- **Bias:** LLMs learn from human-written text and can reflect its biases, which matters when outputs affect people (e.g., screening job applicants).

Just like with the sentiment models above, the best practice is to evaluate an LLM on a sample of your own data that you have labeled by hand before trusting it at scale.

---

## 🕸️ Analyzing Relationships (Network Analysis)

Network analysis (also called graph theory) is about modeling the world as connections. You have **nodes** (the things - people, products, websites) and **edges** (the relationships between them). Once you map out these connections, you can answer questions like: Who's the most influential person in this organization? Which products are always bought together? Where are the bottlenecks in this system?

The go-to Python library for this is `networkx`.

Network analysis relies on representing data as graphs, which can be a bit different from traditional tabular data analysis.

### 🧩 What Is a Graph Data Structure?

A **graph** is a collection of **nodes (vertices)** connected by **edges (links)**. It's a flexible way to represent **relationships** between entities.

- **Nodes (Vertices)** represent _entities_ such as people, cities, or products.
- **Edges (Links)** represent _connections_ or _relationships_ between those entities.

- Edges can be:
  - **Directed** (A → B): order matters (e.g., follower → followed).
  - **Undirected** (A - B): symmetric relationships (e.g., friendships).
- Edges can also carry **weights**, such as distance, cost, or similarity.

📊 **Example:**
In a flight network:

- Nodes == airports
- Edges == routes
- Edge weight == distance or ticket price

### 🧠 Why Graphs Are So Useful in Analytics

Graphs shine whenever relationships are the key to understanding your data - not just the individual data points themselves. Here’s why:

#### Modeling Complex Relationships

Graphs let you naturally model real-world systems:

- Social networks (people → people)
- Supply chains (suppliers → manufacturers → distributors)
- Web links (pages → pages)
- Knowledge graphs (concepts → related concepts)

Traditional relational tables struggle with these many-to-many and recursive relationships.

#### Recommendation Systems

Graphs power many recommendation engines:

- "Users who bought this also bought that" through shared purchase nodes.
- "Friends of your friends" in social graphs.

Algorithms like PageRank, HITS, or Graph Neural Networks (GNNs) build on graph theory.

### 👥 Social & Organizational Network Analysis

Understanding the social structure of an organization can be surprisingly powerful. Who's actually the information hub that everyone relies on? Which teams are isolated? Who bridges different departments?

You can model this by treating people as nodes and their interactions (emails, messages, collaborations) as edges.

**Example:** Find the most central person in a small email network using `networkx` (install with `pip install networkx`):

```python
import networkx as nx

# Here's a sample of who emailed whom
email_data = [
    ('Alice', 'Bob'), ('Alice', 'Charles'), ('Bob', 'Charles'),
    ('David', 'Eve'), ('Eve', 'Alice'), ('David', 'Bob')
]

# Create the network graph
G = nx.Graph()
G.add_edges_from(email_data)

# Calculate degree centrality (basically, who has the most connections?)
centrality = nx.degree_centrality(G)

print(sorted(centrality.items(), key=lambda item: item[1], reverse=True))
# Output:
# [('Alice', 0.75), ('Bob', 0.75), ('Charles', 0.5), ('David', 0.5), ('Eve', 0.5)]
```

Degree centrality is the number of connections a person has divided by the maximum possible number of connections (here, 4, since there are 5 people). Alice and Bob are each connected to 3 of the 4 other people, so their centrality is 3 / 4 = 0.75. Alice and Bob are the most connected people in this network. They're the hubs. If you need to spread information quickly, start with them.

---

## 🛒 Market Basket Analysis & Product Networks

This is the classic recommendation system problem: "Customers who bought this also bought..."

The network approach is pretty intuitive. Each product is a node, and you draw an edge between two products if they were purchased together in the same transaction. Once you have that network built, you can easily find which products are most strongly connected.

**Example:** Find related products:

```python
import networkx as nx

# Each sublist is one customer's shopping basket
transactions = [
    ['Milk', 'Eggs', 'Bread'],
    ['Milk', 'Bread'],
    ['Eggs', 'Diapers'],
    ['Milk', 'Diapers', 'Beer']
]

G = nx.Graph()

# For each transaction, connect all the items to each other
from itertools import combinations
for basket in transactions:
    for (item1, item2) in combinations(basket, 2):
        G.add_edge(item1, item2)

# What products are connected to Milk?
print(list(G.neighbors('Milk')))
# Output: ['Eggs', 'Bread', 'Diapers', 'Beer']
```
