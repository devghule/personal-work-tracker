[← LLM Security, Cost & Agent Reliability](20-llm-security-cost-agent-reliability.md) · [← Roadmap index](README.md) · [Resume & Project Deep-Dive →](22-resume-project-deep-dive.md)

# 21. Python, FastAPI & ML Basics

*Phase 5 · Your AI Edge · Topic 21 of 23  ·  **Priority:** Medium*

> **About:** Your agent project is in Python/FastAPI and you have a published ML paper. Expect Python basics, FastAPI, and questions on your Random Forest results.  
> **Focus:** Python data types, comprehensions · async in Python, GIL · FastAPI + Pydantic · ML basics: overfitting, metrics · Your research paper

### 21.1 List vs tuple vs set vs dict?

A list is ordered and mutable. A tuple is ordered and immutable, so it can be a dict key. A set holds unique items with fast membership checks. A dict maps keys to values with O(1) average lookup.

### 21.2 What are list comprehensions?

A short way to build a list from another iterable with an optional filter, like [x * 2 for x in nums if x > 0]. Generator expressions use parentheses and produce values lazily, saving memory.

### 21.3 What is the GIL?

The Global Interpreter Lock in CPython lets only one thread run Python bytecode at a time. So threads don't speed up CPU-heavy work; use multiprocessing for that. For I/O-bound work, threads or asyncio still help, since the GIL is released while waiting.

### 21.4 How does async work in Python?

asyncio runs an event loop like Node's. You define functions with async def and await I/O calls. While one task waits, others run. FastAPI supports async endpoints natively.

### 21.5 What are decorators in Python?

Functions that wrap another function to add behaviour, like logging, timing, caching or auth. FastAPI uses them for routes, like @app.get('/items').

### 21.6 Why FastAPI?

It's fast, async-first, uses type hints with Pydantic for automatic validation, and generates OpenAPI docs automatically. It feels similar to NestJS DTOs: you declare the shape, and the framework validates it.

### 21.7 What is Pydantic?

A library that validates data using Python type hints. You define a model class, and incoming data is parsed and checked, raising clear errors if invalid. I used it to enforce schema-forced structured output from LLMs, failing closed on bad output.

### 21.8 What is dependency injection in FastAPI?

Using Depends(), you declare what an endpoint needs, like a database session or the current user, and FastAPI provides it per request. It's how you share auth and DB logic cleanly, similar to Nest providers.

### 21.9 What is overfitting and how do you prevent it?

Overfitting is when a model learns the training data too well, including noise, and performs poorly on new data. Prevent it with more data, cross-validation, simpler models, regularization, and for trees, limiting depth or using ensembles like Random Forest.

### 21.10 Explain precision, recall and F1.

Precision: of everything predicted as a class, how many were right. Recall: of all actual items of a class, how many we found. F1 is their harmonic mean, balancing both. For a spam filter, high precision avoids flagging real emails; for disease screening, high recall avoids missing cases.

### 21.11 Summarize your research paper.

I built an 11-class classifier on a public Kaggle dataset of 1,000 student records to support personalized learning. After feature engineering and preprocessing, I compared Random Forest, Naive Bayes and an RNN. Random Forest led with 92% precision, 91% recall and 91% F1. I also proposed an ethical framework for responsible use of student data.

### 21.12 Why did Random Forest beat the RNN?

The data was tabular and small, about 1,000 records. Random Forest handles tabular features and small datasets well and resists overfitting through averaging many trees. RNNs are designed for sequences and need much more data, so they overfit or underfit on this kind of data.

### 21.13 What is a Random Forest?

An ensemble of many decision trees, each trained on a random sample of rows and a random subset of features. The forest predicts by majority vote. Averaging reduces variance, so it's more accurate and stable than a single tree.

### 21.14 Why did Naive Bayes do worst?

Naive Bayes assumes features are independent of each other given the class. Student features like attendance, study time and grades are clearly related, so that assumption breaks and accuracy drops. It's still a fast, useful baseline.

### 21.15 What is feature engineering?

Creating or transforming input features to help the model: encoding categories, scaling numbers, handling missing values, combining fields. Good features often matter more than the choice of algorithm.

### 21.16 How do you split data for training and testing?

Hold out a test set, often 20%, that the model never sees during training. Use cross-validation on the training data to tune settings. For imbalanced classes, use a stratified split so each class appears in the same proportions.

### 21.17 What ethical issues come with student data?

Privacy and consent, bias that could unfairly label some groups, transparency about how predictions are made, and the risk of decisions being fully automated. My framework argued for consent, anonymization, explainability and keeping humans in the loop.

### 21.18 What are Pandas and NumPy used for?

NumPy provides fast arrays and math operations. Pandas builds on it with DataFrames for loading, cleaning, filtering, grouping and joining tabular data. I used them for preprocessing in my research.

### 21.19 Python `*args` and `**kwargs`?

`*args` collects extra positional arguments into a tuple, and `**kwargs` collects extra keyword arguments into a dict. They're used for flexible function signatures and wrappers like decorators.

### 21.20 Mutable default argument trap?

def f(items=[]) shares the same list across all calls, so values accumulate unexpectedly. Use items=None and create a new list inside the function.

---

[← LLM Security, Cost & Agent Reliability](20-llm-security-cost-agent-reliability.md) · [← Roadmap index](README.md) · [Resume & Project Deep-Dive →](22-resume-project-deep-dive.md)
