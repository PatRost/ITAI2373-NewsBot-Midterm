# NewsBot 2.0 — Practical Tutorials

## 1. Introduction

This tutorial guide provides hands-on examples demonstrating the capabilities of the NewsBot Intelligence System 2.0.

The tutorials introduce users to advanced Natural Language Processing techniques through practical news analysis exercises.

Each tutorial includes a learning objective, implementation steps, example code, expected behavior, and key learning outcomes.

**Course:** ITAI 2373 — Natural Language Processing

**Project:** NewsBot Intelligence System 2.0

**Platform:** Google Colab

## 2. Prerequisites

Before beginning these tutorials:

- Access the NewsBot GitHub repository.
- Open the final project notebook in Google Colab.
- Complete the environment setup.
- Load and prepare the BBC news dataset.
- Initialize all required NLP components.
- Execute the integrated system initialization cells.
- Confirm that the `newsbot2` instance is available.

Refer to INSTALLATION_GUIDE.md for detailed setup instructions.

The following examples are intended to run in the initialized NewsBot 2.0 notebook environment.

## Tutorial 1: Exploring the News Dataset

### Learning Objective

Understand the structure, size, and category distribution of the news dataset.

### Step 1: Display Dataset Information

```python
print("Dataset dimensions:")
print(newsbot2.articles.shape)

print("\nAvailable columns:")
print(newsbot2.articles.columns.tolist())
```

### Step 2: Display Sample Articles

```python
display(newsbot2.articles.head())
```

### Step 3: Examine Category Distribution

```python
print(newsbot2.articles["Category"].value_counts())
```

### Step 4: Visualize Category Distribution

```python
import matplotlib.pyplot as plt

newsbot2.articles["Category"].value_counts().plot(
    kind="bar",
    title="News Article Distribution by Category"
)

plt.xlabel("News Category")
plt.ylabel("Number of Articles")
plt.tight_layout()
plt.show()
```

### Expected Results

The evaluated reference dataset contains 1,440 prepared news articles distributed across five categories:

- Business
- Entertainment
- Politics
- Sport
- Technology

### Learning Outcome

Users learn how dataset exploration supports data quality assessment, category distribution analysis, and machine learning preparation.

## Tutorial 2: Comprehensive Article Analysis

### Learning Objective

Understand how multiple NLP components work together within a unified analytical system.

### Step 1: Select an Article

```python
article = newsbot2.articles.iloc[0]["Text"]

print(article[:1000])
```

### Step 2: Execute Comprehensive Analysis

```python
analysis = newsbot2.comprehensive_analysis(article)
```

### Step 3: Review Analysis Status

```python
print("Overall status:", analysis["status"])

print(
    "Successful components:",
    analysis["successful_components"]
)

print(
    "Total components:",
    analysis["total_components"]
)

print(
    "Processing time:",
    analysis["processing_seconds"],
    "seconds"
)
```

### Step 4: Examine Individual Results

```python
for component in [
    "classification",
    "sentiment",
    "entities",
    "topics",
    "summary",
    "enhancements",
    "language",
    "related_articles"
]:
    print("\nComponent:", component)
    print(analysis[component])
```

### Expected Results

The system attempts eight analytical operations and provides component-level results and execution status.

The reference integration test successfully completed all eight operations.

### Learning Outcome

Users understand how independent NLP components can be combined into a comprehensive news intelligence platform.

## Tutorial 3: News Classification

### Learning Objective

Understand automatic text classification and prediction confidence.

### Step 1: Define a Sample Article

```python
sample_text = """
Technology companies are investing heavily in artificial
intelligence and cloud computing to improve business
operations and develop innovative digital services.
"""
```

### Step 2: Classify the Article

```python
classifier = newsbot2.components["Classification"]

prediction = classifier.predict_with_confidence(
    sample_text
)

print(prediction)
```

### Step 3: Examine Prediction Details

```python
print(
    "Predicted category:",
    prediction["primary_category"]
)

print(
    "Confidence:",
    prediction["confidence"]
)

print(
    "Alternative categories:",
    prediction["alternative_categories"]
)
```

### Expected Results

The classifier returns a predicted category, confidence score, and alternative predictions.

Technology is a reasonable expected category for this example, although the actual prediction must be determined by executing the model.

### Learning Outcome

Users learn how supervised machine learning supports automatic document classification and how confidence scores help interpret predictions.

## Tutorial 4: Sentiment Analysis

### Learning Objective

Understand how NLP identifies emotional tone and sentiment patterns in text.

### Step 1: Examine Dataset Sentiment

```python
print(
    newsbot2.articles["Sentiment"].value_counts()
)
```

### Step 2: Visualize Sentiment Distribution

```python
newsbot2.articles["Sentiment"].value_counts().plot(
    kind="bar",
    title="News Sentiment Distribution"
)

plt.xlabel("Sentiment")
plt.ylabel("Number of Articles")
plt.tight_layout()
plt.show()
```

### Step 3: Compare Sentiment Across Categories

```python
import pandas as pd

sentiment_table = pd.crosstab(
    newsbot2.articles["Category"],
    newsbot2.articles["Sentiment"]
)

display(sentiment_table)
```

### Step 4: Visualize Category-Level Sentiment

```python
sentiment_table.plot(
    kind="bar",
    stacked=True,
    figsize=(10, 5)
)

plt.title("Sentiment by News Category")
plt.xlabel("Category")
plt.ylabel("Number of Articles")
plt.tight_layout()
plt.show()
```

### Expected Results

Users can examine the distribution of positive, negative, and neutral sentiment and compare sentiment patterns across news categories.

### Learning Outcome

Users understand how sentiment analysis transforms unstructured text into measurable analytical information.

Sentiment scores describe article language and should not be interpreted as direct measurements of public opinion.

## Tutorial 5: Topic Modeling

### Learning Objective

Understand how unsupervised learning discovers hidden themes within news documents.

### Step 1: Access the Topic Discovery Component

```python
topic_model = newsbot2.components["Topic Discovery"]

print("Number of topics:", topic_model.n_topics)
```

### Step 2: Examine Topic Vocabulary

```python
for topic_id, topic in enumerate(
    topic_model.model.components_
):
    top_indices = topic.argsort()[-10:][::-1]

    top_words = [
        topic_model.feature_names[i]
        for i in top_indices
    ]

    print(
        f"Topic {topic_id + 1}:",
        ", ".join(top_words)
    )
```

### Step 3: Examine Document Topic Probabilities

```python
print(
    topic_model.topic_distribution[:5]
)
```

### Step 4: Visualize Topic Distribution

```python
pd.Series(
    topic_model.dominant_topics
).value_counts().sort_index().plot(
    kind="bar",
    title="Dominant Topic Distribution"
)

plt.xlabel("Topic")
plt.ylabel("Number of Articles")
plt.tight_layout()
plt.show()
```

### Expected Results

The evaluated LDA model contains five topics and a vocabulary of 5,000 features.

Each topic is represented by important words and document-level topic probabilities.

### Learning Outcome

Users learn the difference between supervised classification and unsupervised topic discovery.

Topic modeling identifies statistical patterns rather than predefined categories.

## Tutorial 6: Named Entity Recognition

### Learning Objective

Understand how NLP extracts important people, organizations, locations, and other named entities.

### Step 1: Define Example Text

```python
entity_text = """
Microsoft announced a new artificial intelligence
investment in Houston, Texas. The company plans to
expand its cloud computing infrastructure.
"""
```

### Step 2: Analyze the Text

```python
entity_analysis = newsbot2.comprehensive_analysis(
    entity_text
)
```

### Step 3: Display Extracted Entities

```python
print(entity_analysis["entities"])
```

### Expected Results

The system attempts to identify named entities and available relationship information.

Microsoft and Houston are examples of entities that may be recognized by the underlying NLP model.

### Learning Outcome

Users understand how named entity recognition converts unstructured text into structured information.

Automatically extracted entities and relationships require validation before being used for important conclusions.

## Tutorial 7: Text Summarization

### Learning Objective

Compare extractive and abstractive summarization approaches.

### Step 1: Select a News Article

```python
article = newsbot2.articles.iloc[0]["Text"]

print("Original article:")
print(article)
```

### Step 2: Access the Summarization Component

```python
summarizer = newsbot2.components["Summarization"]
```

### Step 3: Generate an Extractive Summary

```python
extractive = summarizer.extractive_summary(
    article,
    num_sentences=4
)

print("Extractive summary:")
print(extractive)
```

### Step 4: Generate an Abstractive Summary

```python
abstractive = summarizer.abstractive_summary(
    article,
    max_tokens=100
)

print("Abstractive summary:")
print(abstractive)
```

### Step 5: Compare the Results

Review both summaries and consider:

- Which summary is easier to understand?
- Which summary preserves more important information?
- Does either summary omit essential details?
- Does the generated summary introduce unsupported information?

### Expected Results

The extractive approach selects important sentences from the original article.

The abstractive approach generates a shorter representation using a language generation model.

### Learning Outcome

Users understand the strengths and limitations of different summarization techniques.

Generated summaries must be reviewed for factual consistency.

## Tutorial 8: Semantic Search

### Learning Objective

Understand how semantic similarity supports intelligent information retrieval.

### Step 1: Select a Reference Article

```python
article = newsbot2.articles.iloc[0]["Text"]
```

### Step 2: Retrieve Related Articles

```python
search_results = newsbot2.comprehensive_analysis(
    article
)

print(search_results["related_articles"])
```

### Step 3: Explore Natural Language Search

```python
result = newsbot2.query_interface(
    "Show me technology news"
)

print(result["response"])
```

### Expected Results

The integrated semantic retrieval component attempts to identify articles with related content.

The conversational search example retrieves information according to the supported query interpretation and available dataset.

### Learning Outcome

Users understand how contextual text representations support related-document retrieval and how natural language interfaces simplify information discovery.

## Tutorial 9: Content Enhancement

### Learning Objective

Explore how NLP extracts additional contextual information from news articles.

### Step 1: Define Example Content

```python
enhancement_text = """
A technology company reported a 15 percent increase
in annual revenue. The organization plans to invest
$20 million in artificial intelligence research
over the next three years.
"""
```

### Step 2: Execute Content Analysis

```python
enhanced = newsbot2.comprehensive_analysis(
    enhancement_text
)
```

### Step 3: Review Enhancement Results

```python
print(enhanced["enhancements"])
```

### Expected Results

The enhancement component attempts to identify relevant contextual information, claims, and numerical details.

### Learning Outcome

Users understand how automated content enhancement can support deeper document analysis.

Extracted claims and statistics are not independently verified facts.

## Tutorial 10: Multilingual Intelligence

### Learning Objective

Explore language detection and multilingual processing.

### Step 1: Prepare Multilingual Examples

```python
language_examples = {
    "English": (
        "Artificial intelligence is transforming "
        "modern technology."
    ),
    "French": (
        "L'intelligence artificielle transforme "
        "les technologies modernes."
    ),
    "Spanish": (
        "La inteligencia artificial está "
        "transformando la tecnología moderna."
    )
}
```

### Step 2: Analyze Each Example

```python
for expected_language, text in language_examples.items():

    result = newsbot2.comprehensive_analysis(text)

    print("\nExpected language:", expected_language)
    print("Input:", text)
    print("Language analysis:", result["language"])
```

### Step 3: Compare the Results

Examine whether the system correctly identifies each language and review any available translation or multilingual processing information.

### Expected Results

The language component attempts to identify the language of each input.

Actual detection results depend on the language detection model, text length, and available resources.

### Learning Outcome

Users understand the importance of multilingual NLP and the challenges associated with processing different languages.

This exercise does not constitute a formal multilingual accuracy benchmark.

## Tutorial 11: Conversational Intelligence

### Learning Objective

Understand how intent recognition, query processing, and response generation support natural language interaction.

### Step 1: Reset the Conversation

```python
newsbot2.conversation.reset_conversation()
```

### Step 2: Prepare Example Queries

```python
queries = [
    "Show me 3 positive technology articles",
    "Analyze sentiment in business",
    "Compare politics and entertainment"
]
```

### Step 3: Execute the Queries

```python
for query in queries:

    result = newsbot2.query_interface(query)

    print("\nUser:", query)
    print("Intent:", result.get("intent"))
    print("Confidence:", result.get("confidence"))
    print("NewsBot:", result.get("response"))
    print("-" * 60)
```

### Step 4: Explore Additional Queries

```python
result = newsbot2.query_interface(
    "Find negative political news"
)

print(result["response"])
```

### Expected Results

The system attempts to identify the user's intent, extract relevant query information, and generate an appropriate response.

### Learning Outcome

Users understand how conversational AI combines language understanding, information retrieval, context management, and response generation.

## Tutorial 12: Batch Article Processing

### Learning Objective

Understand how multiple articles can be analyzed efficiently through an integrated processing pipeline.

### Step 1: Select Five Articles

```python
sample_articles = newsbot2.articles.sample(
    n=5,
    random_state=42
)["Text"].tolist()
```

### Step 2: Execute Batch Analysis

```python
batch_results = newsbot2.batch_analysis(
    sample_articles
)
```

### Step 3: Create a Results Table

```python
batch_summary = pd.DataFrame([
    {
        "Article": i + 1,
        "Status": result.get("status"),
        "Successful Components": result.get(
            "successful_components"
        ),
        "Processing Seconds": result.get(
            "processing_seconds"
        )
    }
    for i, result in enumerate(batch_results)
])

display(batch_summary)
```

### Expected Results

The system generates individual analysis results for the selected articles.

Processing times may vary depending on article length, available resources, and cached results.

### Learning Outcome

Users understand batch processing, system integration, performance monitoring, and scalable analytical workflows.

## Tutorial 13: System Performance and Caching

### Learning Objective

Understand how caching can reduce repeated computational work.

### Step 1: Select an Article

```python
article = newsbot2.articles.iloc[0]["Text"]
```

### Step 2: Measure Repeated Analysis

```python
import time

start = time.perf_counter()

first_result = newsbot2.comprehensive_analysis(
    article
)

first_time = time.perf_counter() - start

start = time.perf_counter()

second_result = newsbot2.comprehensive_analysis(
    article
)

second_time = time.perf_counter() - start

print("First call:", first_time, "seconds")
print("Second call:", second_time, "seconds")
```

### Step 3: Examine Cache Information

```python
print(
    "First result cached:",
    first_result.get("cached")
)

print(
    "Second result cached:",
    second_result.get("cached")
)
```

### Expected Results

Repeated analysis may execute faster when previously generated results are available in the cache.

The first call may also use cached results if the article was analyzed earlier.

### Learning Outcome

Users understand the role of caching in improving system responsiveness and reducing unnecessary computation.

A controlled cold-cache benchmark would require a fresh cache and repeated measurements.

## Tutorial 14: Understanding System Evaluation

### Learning Objective

Understand how machine learning and NLP systems are evaluated using appropriate performance metrics.

### Step 1: Complete the Evaluation Section

Execute Section 7 of the NewsBot 2.0 notebook.

### Step 2: Review Evaluation Metrics

```python
display(evaluation_metrics_df)
```

### Step 3: Examine Classification Results

```python
display(classification_results_df.head())
```

### Step 4: Review Other Component Evaluations

```python
display(topic_evaluation_df)

display(summarization_evaluation_df)

display(user_experience_df)
```

### Step 5: Examine the Reference Results

| Evaluation Metric | Reference Result |
|---|---:|
| Classification testing articles | 288 |
| Correct classifications | 276 |
| Classification accuracy | 95.83% |
| Macro precision | 95.80% |
| Macro recall | 95.21% |
| Macro F1-score | 95.43% |
| Weighted F1-score | 95.79% |
| Functional tests passed | 44/44 |
| Failed functional tests | 0 |
| Functional test errors | 0 |

### Step 6: Interpret the Results

Consider the following questions:

- Why is classification accuracy important?
- Why should precision, recall, and F1-score also be examined?
- Which news categories performed better than others?
- What limitations exist in automated summarization evaluation?
- Why does passing all functional tests not guarantee perfect real-world accuracy?

### Learning Outcome

Users understand that system evaluation requires multiple metrics, controlled testing, and careful interpretation of results.

## Tutorial 15: Complete News Intelligence Workflow

### Learning Objective

Combine multiple NLP capabilities into a practical news intelligence scenario.

### Scenario

A business analyst wants to identify technology news, examine positive coverage, analyze individual articles, and generate concise summaries.

### Step 1: Search for Relevant News

```python
search = newsbot2.query_interface(
    "Show me 3 positive technology articles"
)

print(search["response"])
```

### Step 2: Select Technology Articles

```python
technology_articles = newsbot2.articles[
    newsbot2.articles["Category"].str.lower() == "tech"
]

positive_technology = technology_articles[
    technology_articles["Sentiment"].str.lower()
    == "positive"
]

display(positive_technology.head(3))
```

### Step 3: Analyze a Relevant Article

```python
if not positive_technology.empty:

    article = positive_technology.iloc[0]["Text"]

    analysis = newsbot2.comprehensive_analysis(
        article
    )

    print("Classification:")
    print(analysis["classification"])

    print("\nSentiment:")
    print(analysis["sentiment"])

    print("\nSummary:")
    print(analysis["summary"])

    print("\nEntities:")
    print(analysis["entities"])

    print("\nRelated articles:")
    print(analysis["related_articles"])

else:
    print("No matching articles were found.")
```

### Step 4: Interpret the Findings

Review the generated results and identify:

- The main subject of the article.
- Important organizations or individuals.
- The overall sentiment.
- Key information presented in the summary.
- Related articles that support further research.

### Expected Results

The workflow demonstrates how multiple NLP capabilities can support a practical information discovery and analysis task.

### Learning Outcome

Users understand how individual NLP techniques can be integrated into a complete analytical workflow that supports real-world research and business intelligence scenarios.

## 3. Recommended Learning Path

| Tutorial | Topic | Difficulty |
|---|---|---|
| 1 | Dataset exploration | Beginner |
| 2 | Comprehensive analysis | Beginner |
| 3 | Classification | Beginner |
| 4 | Sentiment analysis | Beginner |
| 5 | Topic modeling | Intermediate |
| 6 | Named entity recognition | Intermediate |
| 7 | Text summarization | Intermediate |
| 8 | Semantic search | Intermediate |
| 9 | Content enhancement | Intermediate |
| 10 | Multilingual intelligence | Intermediate |
| 11 | Conversational intelligence | Intermediate |
| 12 | Batch processing | Intermediate |
| 13 | Performance and caching | Advanced |
| 14 | System evaluation | Advanced |
| 15 | Complete analytical workflow | Advanced |

## 4. Practice Exercises

After completing the tutorials, users are encouraged to explore the following exercises independently:

1. Compare classification predictions across five different articles.
2. Identify the category with the highest proportion of positive sentiment.
3. Examine the most important words associated with each discovered topic.
4. Compare extractive and abstractive summaries for three articles.
5. Analyze multilingual text written in additional languages.
6. Experiment with different natural language queries.
7. Compare processing times for different batch sizes.
8. Investigate classification errors using the evaluation results.
9. Identify potential sources of bias in the news dataset.
10. Propose an improvement to the NewsBot system.

## 5. Responsible AI Considerations

When completing these tutorials, users should recognize that:

- Machine learning predictions may contain errors.
- Generated summaries may introduce inaccuracies.
- Sentiment analysis may misunderstand sarcasm or cultural context.
- Translation quality varies across languages.
- Topic modeling requires human interpretation.
- Entity relationships do not necessarily establish factual connections.
- Functional testing does not guarantee production reliability.
- Automated analysis should support rather than replace human judgment.

## 6. Additional Documentation

For further information, refer to:

- TECHNICAL_DOCUMENTATION.md
- INSTALLATION_GUIDE.md
- API_REFERENCE.md
- USER_GUIDE.md
- FAQ.md
- BUSINESS_DOCUMENTATION.md
- EVALUATION_REPORT.md

## 7. Conclusion

These tutorials demonstrate how NewsBot Intelligence System 2.0 combines advanced natural language processing techniques into a unified analytical platform.

Through practical exercises, users gain experience with classification, sentiment analysis, topic modeling, named entity recognition, summarization, semantic search, multilingual intelligence, conversational AI, system integration, and performance evaluation.

The tutorials reinforce the learning objectives of ITAI 2373 and demonstrate how NLP techniques can support practical information discovery, research, and business intelligence applications.



---

## Executable Tutorial Notebooks

The following companion notebooks provide practical,
step-by-step learning exercises for the four core
NewsBot 2.0 modules.

| Tutorial | Notebook |
|---|---|
| Advanced Content Analysis | [Open Tutorial 01](../tutorials/Tutorial_01_Advanced_Content_Analysis.ipynb) |
| Language Understanding and Generation | [Open Tutorial 02](../tutorials/Tutorial_02_Language_Understanding.ipynb) |
| Multilingual Intelligence | [Open Tutorial 03](../tutorials/Tutorial_03_Multilingual_Intelligence.ipynb) |
| Conversational Interface | [Open Tutorial 04](../tutorials/Tutorial_04_Conversational_Interface.ipynb) |

### Prerequisites

- Google Colab or Jupyter Notebook.
- Required project dependencies.
- BBC News Classification dataset.
- Initialized NewsBot 2.0 system.

### Execution Instructions

Initialize the main NewsBot 2.0 project through Section 6.

Execute the tutorial examples in the same Python runtime
where the newsbot2 object is available.

Each tutorial includes:

- Learning objectives.
- Step-by-step instructions.
- Executable Python examples.
- Practical exercises.
- Expected behavior.
- Reflection questions.
