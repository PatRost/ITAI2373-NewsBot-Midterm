# NewsBot 2.0 — API Reference

## 1. Introduction

This document describes the Python application programming interface (API) of the NewsBot Intelligence System 2.0.

The API provides developers with access to integrated news analysis, classification, topic discovery, summarization, semantic retrieval, multilingual processing, conversational interaction, and performance evaluation.

NewsBot 2.0 currently exposes its functionality through Python classes and methods within the Google Colab notebook. A separately deployed REST API is not required to use the current implementation.

## 2. System Initialization

### Class: NewsBot2IntegratedSystem

The NewsBot2IntegratedSystem class serves as the central integration layer for the NLP components.

**Constructor:**

`NewsBot2IntegratedSystem(config)`

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| config | Configuration object or dictionary | System configuration settings |

**Example:**

```python
newsbot2 = NewsBot2IntegratedSystem(config)
```

The notebook automatically initializes the integrated system after the required components have been prepared.

Developers should reuse the initialized `newsbot2` instance when performing analysis.

## 3. Integrated System API

### 3.1 Comprehensive Article Analysis

**Method:**

`comprehensive_analysis(article_text)`

**Description:**

Performs comprehensive analysis of an individual news article using the integrated NLP components.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| article_text | str | News article content |

**Returns:** Dictionary containing component-level analysis results, execution status, and performance information.

**Example:**

```python
article = newsbot2.articles.iloc[0]["Text"]

result = newsbot2.comprehensive_analysis(article)

print(result)
```

**Analysis components:**

| Result Key | Description |
|---|---|
| classification | Predicted news category and confidence |
| sentiment | Sentiment analysis results |
| entities | Extracted named entities |
| topics | Identified article topics |
| summary | Generated article summary |
| enhancements | Additional contextual information |
| language | Language analysis results |
| related_articles | Semantically related articles |

**Additional result fields:**

- status
- successful_components
- total_components
- processing_seconds

Individual component results contain execution status and the generated result or error information.

### 3.2 Batch Article Analysis

**Method:**

`batch_analysis(articles)`

**Description:**

Processes multiple news articles through the integrated analysis engine.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| articles | list | Collection of article text strings |

**Returns:** List of article analysis results.

**Example:**

```python
articles = newsbot2.articles["Text"].head(5).tolist()

results = newsbot2.batch_analysis(articles)

for result in results:
    print(result["status"])
```

Batch processing is useful for analyzing multiple articles and comparing their results.

### 3.3 Natural Language Query Interface

**Method:**

`query_interface(user_query)`

**Description:**

Processes natural language requests through the conversational interface.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| user_query | str | User's natural language request |

**Returns:** Dictionary containing the interpreted query, detected intent, confidence, extracted entities, response, and supporting results.

**Example:**

```python
result = newsbot2.query_interface(
    "Show me 3 positive technology articles"
)

print(result["response"])
```

**Response fields:**

| Field | Description |
|---|---|
| query | Original user query |
| intent | Detected user intention |
| confidence | Intent classification confidence |
| entities | Information extracted from the query |
| response | Generated user-facing response |
| results | Supporting analytical results |
| follow_up | Follow-up information |

### 3.4 Insights Report Generation

**Method:**

`generate_insights_report(...)`

**Description:**

Generates analytical insights from a collection of news articles.

The reporting functionality supports dataset-level analysis and provides information about news categories, sentiment, topics, and other available analytical results.

The complete report-generation example and its configuration options are available in Section 6 of the project notebook.

### 3.5 Performance Reporting

**Method:**

`get_performance_report()`

**Description:**

Retrieves performance information collected by the integrated system.

**Example:**

```python
performance = newsbot2.get_performance_report()

print(performance)
```

Performance reporting supports monitoring and identifying potential optimization opportunities.

## 4. News Classification API

The classification component predicts news categories and provides confidence information.

### 4.1 Predict Category with Confidence

**Method:**

`predict_with_confidence(article_text)`

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| article_text | str | Article content to classify |

**Returns:** Dictionary containing classification results.

| Field | Description |
|---|---|
| primary_category | Predicted news category |
| confidence | Confidence associated with the prediction |
| alternative_categories | Alternative category predictions |

**Supported categories:**

- Business
- Entertainment
- Politics
- Sport
- Technology

The classifier achieved 95.83% accuracy on the evaluated set of 288 testing articles.

Confidence scores represent model estimates and should not be interpreted as guarantees of correctness.

## 5. Topic Discovery API

The topic discovery component uses Latent Dirichlet Allocation to identify hidden themes within news articles.

### 5.1 Available Model Attributes

| Attribute | Description |
|---|---|
| model | Trained LDA model |
| vectorizer | Text vectorization component |
| n_topics | Number of modeled topics |
| document_matrix | Document-term representation |
| topic_distribution | Document-level topic probabilities |
| feature_names | Vocabulary features |
| dominant_topics | Dominant topic assignments |

### 5.2 Reference Model Configuration

| Configuration | Value |
|---|---:|
| Reference documents | 1,440 |
| Vocabulary features | 5,000 |
| Number of topics | 5 |

Topic discovery supports thematic exploration and identification of patterns within the news corpus.

Topic assignments represent statistical patterns and do not necessarily correspond directly to predefined news categories.

## 6. Sentiment Analysis API

Sentiment analysis is accessible through the integrated article analysis interface.

**Example:**

```python
article = newsbot2.articles.iloc[0]["Text"]

analysis = newsbot2.comprehensive_analysis(article)

print(analysis["sentiment"])
```

The sentiment component supports:

- Positive sentiment identification.
- Negative sentiment identification.
- Neutral sentiment identification.
- Sentiment score analysis.
- Category-level sentiment comparisons.

The reference dataset includes Compound and Sentiment fields.

Temporal sentiment tracking requires publication dates, which are unavailable in the current BBC reference dataset.

## 7. Entity Mapping API

Entity analysis is accessible through the integrated system.

**Example:**

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["entities"])
```

The entity mapping component supports named entity extraction and relationship analysis.

Entity types may include:

- People.
- Organizations.
- Locations.
- Dates.
- Monetary values.

Entity relationship mapping supports the exploration of connections between extracted entities.

Entity extraction results depend on the capabilities and accuracy of the underlying NLP models.

## 8. Summarization API

The summarization component provides multiple approaches to generating concise article summaries.

### 8.1 Extractive Summarization

**Method:**

`extractive_summary(article_text, num_sentences=4)`

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| article_text | str | Required | Original article content |
| num_sentences | int | 4 | Requested number of summary sentences |

**Description:**

Selects important sentences from the original article to create a shorter representation of its content.

### 8.2 Abstractive Summarization

**Method:**

`abstractive_summary(article_text, max_tokens=100)`

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| article_text | str | Required | Original article content |
| max_tokens | int | 100 | Configured summary token limit |

**Description:**

Uses a language generation model to produce a concise summary of the article.

### 8.3 Flexible Article Summarization

**Method:**

`summarize_article(article_text, summary_type='balanced')`

**Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| article_text | str | Required | Original article content |
| summary_type | str | balanced | Requested summarization approach |

**Description:**

Provides a configurable interface for article summarization.

### 8.4 Integrated Summarization Example

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["summary"])
```

Generated summaries should be reviewed for factual accuracy before being used in professional or high-stakes applications.

## 9. Semantic Search API

Semantic search identifies relevant articles based on contextual meaning rather than relying exclusively on exact keyword matches.

### 9.1 Integrated Semantic Retrieval

**Example:**

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["related_articles"])
```

### 9.2 Natural Language Search

```python
result = newsbot2.query_interface(
    "Show me technology news"
)

print(result["response"])
```

Semantic search supports article discovery, related-content retrieval, and natural language exploration of the available news corpus.

## 10. Content Enhancement API

Content enhancement provides additional analytical information extracted from article content.

**Example:**

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["enhancements"])
```

The component supports the identification of contextual information, claims, statistics, and other relevant article characteristics.

Extracted claims should not be interpreted as independently verified facts.

## 11. Multilingual Intelligence API

The multilingual intelligence component supports language detection, translation, cross-lingual analysis, and cultural context exploration.

### 11.1 Integrated Language Analysis

**Example:**

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["language"])
```

### 11.2 Multilingual Processing Capabilities

| Capability | Description |
|---|---|
| Language detection | Identifies the language of input text |
| Translation | Supports conversion between available languages |
| Cross-lingual analysis | Supports comparison of multilingual content |
| Cultural context | Provides contextual linguistic information |

Translation availability may depend on external services and network connectivity.

Additional annotated datasets and human evaluation are required to establish multilingual accuracy and translation quality.

## 12. Conversational Interface API

### Class: ConversationalInterface

The ConversationalInterface class manages natural language interaction, query interpretation, response generation, and conversation context.

### 12.1 Constructor

`ConversationalInterface(newsbot_system)`

**Parameters:**

| Parameter | Description |
|---|---|
| newsbot_system | Reference to the NewsBot system |

The integrated system initializes and exposes its conversational interface through `newsbot2.conversation`.

### 12.2 Intent Classification

**Method:**

`classify_intent(user_query)`

**Description:**

Identifies the intended action associated with a natural language query.

**Example:**

```python
intent = newsbot2.conversation.classify_intent(
    "Compare business and technology news"
)

print(intent)
```

### 12.3 Query Entity Extraction

**Method:**

`extract_query_entities(user_query)`

**Description:**

Extracts relevant information from a user's query, including supported categories, sentiment preferences, and other search criteria.

**Example:**

```python
entities = newsbot2.conversation.extract_query_entities(
    "Show me 3 positive technology articles"
)

print(entities)
```

### 12.4 Query Processing

**Method:**

`process_query(user_query, conversation_context=None)`

**Parameters:**

| Parameter | Default | Description |
|---|---|---|
| user_query | Required | Natural language request |
| conversation_context | None | Optional conversation context |

**Description:**

Processes a user request and coordinates intent recognition, entity extraction, retrieval, and response generation.

### 12.5 Response Generation

**Method:**

`generate_response(query_results, intent, entities)`

**Parameters:**

| Parameter | Description |
|---|---|
| query_results | Results retrieved or generated during query processing |
| intent | Identified query intention |
| entities | Extracted query information |

**Description:**

Converts analytical results into a user-friendly response.

### 12.6 Follow-Up Handling

**Method:**

`handle_follow_up(...)`

**Description:**

Supports follow-up requests by using available conversational context.

Users can access follow-up functionality through the integrated query interface without directly calling internal conversation methods.

### 12.7 Conversation Reset

**Method:**

`reset_conversation()`

**Description:**

Clears the current conversation context before starting a new interaction.

**Example:**

```python
newsbot2.conversation.reset_conversation()
```

### 12.8 Conversational Usage Example

```python
newsbot2.conversation.reset_conversation()

queries = [
    "Show me 3 positive technology articles",
    "Analyze sentiment in business",
    "Compare politics and entertainment"
]

for query in queries:
    result = newsbot2.query_interface(query)
    print("User:", query)
    print("NewsBot:", result["response"])
```

## 13. System Evaluation API

### Class: NewsBot2Evaluator

The evaluation class provides structured assessment of classification, topic modeling, summarization, and conversational performance.

### 13.1 Classification Evaluation

**Method:**

`evaluate_classification_performance(test_data)`

**Description:**

Evaluates the classifier using labeled testing data.

Evaluation metrics include:

- Accuracy.
- Precision.
- Recall.
- Macro and weighted F1-scores.
- Per-category performance.
- Confusion matrix.
- Confidence calibration.
- Majority-class baseline comparison.

### 13.2 Topic Modeling Evaluation

**Method:**

`evaluate_topic_modeling_quality(documents)`

**Description:**

Evaluates topic modeling characteristics using the supplied document collection.

Evaluation includes topic coherence, diversity, stability, and available interpretability information.

### 13.3 Summarization Evaluation

**Method:**

`evaluate_summarization_quality(articles_and_summaries)`

**Description:**

Evaluates generated summaries using available automated quality indicators.

Evaluation includes:

- Summary compression.
- Lexical coverage.
- Numeric consistency checks.
- Readability estimates.
- Baseline comparison.
- ROUGE metrics when suitable reference summaries are available.

Automated consistency checks do not establish complete factual accuracy.

### 13.4 User Experience Evaluation

**Method:**

`evaluate_user_experience(user_interactions)`

**Description:**

Evaluates the conversational interface using controlled interaction scenarios.

Evaluation includes:

- Intent classification accuracy.
- Task completion.
- Response relevance.
- Response latency.

Actual user satisfaction requires feedback from real users and has not been formally measured.

### 13.5 Evaluation Report Generation

**Method:**

`generate_evaluation_report()`

**Description:**

Combines available evaluation results into a structured system performance report.

**Example:**

```python
report = evaluator.generate_evaluation_report()

print(report)
```

Evaluation outputs are stored in:

`data/results/evaluation/`

## 14. System Attributes

The integrated system exposes information about its available components and reference dataset.

| Attribute | Description |
|---|---|
| articles | Prepared reference news dataset |
| components | Available NLP components |
| component_status | Component availability information |
| conversation | Conversational interface instance |

**Example:**

```python
print(newsbot2.articles.shape)

display(newsbot2.component_status)
```

## 15. Error Handling

The integrated system includes mechanisms for validating inputs and containing component-level failures.

Developers should inspect execution status before using generated results.

**Example:**

```python
result = newsbot2.comprehensive_analysis(article)

print("Overall status:", result["status"])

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
    component_result = result[component]

    print(component, component_result["status"])
```

Potential errors include invalid article content, missing model resources, network failures, unsupported inputs, and unavailable components.

Component-level error handling helps preserve available results when an individual analysis operation fails.

## 16. Performance and Caching

NewsBot 2.0 incorporates performance optimization mechanisms, including:

- Reuse of initialized NLP models.
- Caching of article analysis results.
- Batch article processing.
- Execution time monitoring.
- Component-level performance reporting.

Repeated analysis of identical content may benefit from caching.

Performance results depend on hardware, article length, model configuration, and runtime conditions.

## 17. Developer Best Practices

- Execute all prerequisite notebook cells before accessing the API.
- Reuse the initialized NewsBot system.
- Provide valid article text and natural language queries.
- Inspect component execution status before consuming results.
- Reset conversational context when beginning an unrelated session.
- Process large collections using manageable workloads.
- Avoid exposing authentication credentials.
- Save evaluation outputs before disconnecting the runtime.
- Review generated content before using it for important decisions.

## 18. API Limitations

The current API is designed primarily for notebook-based execution.

Known limitations include:

- No independently validated production REST API deployment.
- Dependence on initialized NLP models and notebook execution order.
- External service dependencies for some multilingual operations.
- Limited temporal analysis due to missing publication dates.
- No formal human evaluation of user satisfaction.
- No independent guarantee of generated content accuracy.
- Potential differences in performance across runtime environments.

## 19. Conclusion

The NewsBot 2.0 Python API provides a unified interface for advanced news analysis, intelligent content generation, semantic retrieval, multilingual processing, conversational interaction, and system evaluation.

Its modular design supports future development, component improvements, additional analytical capabilities, and potential integration with web-based applications.

The integrated API allows developers to access multiple NLP technologies through a consistent and reusable system interface.
