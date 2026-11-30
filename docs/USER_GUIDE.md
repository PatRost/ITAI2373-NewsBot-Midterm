# NewsBot 2.0 — User Guide

## 1. Welcome to NewsBot 2.0

NewsBot Intelligence System 2.0 is an AI-powered news analysis platform designed to help users discover, understand, organize, and analyze news articles efficiently.

The system combines advanced Natural Language Processing (NLP) techniques with machine learning and conversational artificial intelligence to transform large collections of news articles into useful and accessible information.

NewsBot 2.0 was developed as the final project for ITAI 2373 — Natural Language Processing, extending the original midterm NewsBot Intelligence System.

## 2. Who Can Use NewsBot 2.0?

NewsBot 2.0 is designed for a variety of potential users:

- Students conducting academic research.
- Journalists exploring news coverage.
- Business analysts monitoring industry developments.
- Researchers identifying emerging topics.
- Marketing professionals analyzing public sentiment in news coverage.
- Organizations conducting media intelligence.
- Individuals interested in understanding news more efficiently.

Users do not need advanced machine learning knowledge to interact with the system through its natural language query interface. Basic familiarity with Google Colab is recommended.

## 3. What Can NewsBot 2.0 Do?

NewsBot 2.0 provides nine integrated NLP components.

| Feature | What It Does | User Benefit |
|---|---|---|
| News Classification | Automatically identifies article categories | Organizes news efficiently |
| Topic Discovery | Identifies hidden themes across articles | Reveals important content patterns |
| Sentiment Analysis | Identifies positive, negative, or neutral sentiment | Helps users understand news tone |
| Entity Mapping | Identifies people, organizations, locations, and relationships | Reveals important entities and connections |
| Text Summarization | Generates shorter versions of articles | Reduces reading time |
| Semantic Search | Finds articles with similar meanings | Improves information discovery |
| Content Enhancement | Extracts additional contextual information | Supports deeper understanding |
| Multilingual Intelligence | Detects languages and supports translation | Improves access to multilingual content |
| Conversational Interface | Processes natural language requests | Simplifies interaction with the system |

## 4. Getting Started

### Step 1: Access the Project

Visit the NewsBot GitHub repository:

https://github.com/PatRost/ITAI2373-NewsBot-Midterm

Locate the NewsBot 2.0 final project notebook.

### Step 2: Open Google Colab

Visit:

https://colab.research.google.com/

Open the NewsBot 2.0 notebook from GitHub or upload a downloaded copy.

### Step 3: Prepare the Environment

Follow the instructions in INSTALLATION_GUIDE.md to configure the environment, install dependencies, and prepare the dataset.

### Step 4: Run the Notebook

Execute the notebook cells sequentially, beginning with the setup and installation section.

Wait for the required models and system components to initialize.

### Step 5: Start Using NewsBot

Once the integrated NewsBot 2.0 system has been initialized, users can analyze articles, submit natural language queries, and explore available results.

## 5. Understanding the News Dataset

The evaluated version of NewsBot 2.0 contains 1,440 prepared BBC news articles.

Articles are organized into five categories:

| Category | Example Content |
|---|---|
| Business | Companies, financial markets, and economic developments |
| Entertainment | Movies, music, television, and celebrities |
| Politics | Government, elections, and political developments |
| Sport | Competitions, athletes, and sporting events |
| Technology | Computing, digital innovation, and technology companies |

The system analyzes the available dataset rather than automatically retrieving current news from the internet.

## 6. Using the Conversational Interface

The conversational interface allows users to interact with NewsBot using natural language.

Users can submit questions and requests instead of manually searching through individual articles.

### Example 1: Search for Technology News

User query:

"Show me technology news"

Expected behavior:

NewsBot interprets the request, identifies the technology category, and retrieves relevant articles from the available dataset.

### Example 2: Find Positive News

User query:

"Show me 3 positive technology articles"

Expected behavior:

NewsBot identifies the requested category, sentiment preference, and number of articles before returning relevant results.

### Example 3: Analyze Sentiment

User query:

"Analyze sentiment in business"

Expected behavior:

NewsBot analyzes the sentiment distribution of business articles and presents available analytical insights.

### Example 4: Compare News Categories

User query:

"Compare politics and entertainment"

Expected behavior:

NewsBot compares available information about political and entertainment news articles.

### Example 5: Find Negative Political News

User query:

"Find negative political news"

Expected behavior:

NewsBot retrieves political articles associated with negative sentiment.

## 7. Submitting a Query in Google Colab

Users can submit a query through the integrated NewsBot interface using the following code:

```python
result = newsbot2.query_interface(
    "Show me 3 positive technology articles"
)

print(result["response"])
```

To ask a different question, replace the text inside the quotation marks.

For example:

```python
result = newsbot2.query_interface(
    "Compare politics and entertainment"
)

print(result["response"])
```

The system interprets the request and returns a response based on the available dataset and supported query types.

## 8. Analyzing an Individual News Article

NewsBot 2.0 provides comprehensive article analysis through a unified interface.

### Step 1: Select an Article

```python
article = newsbot2.articles.iloc[0]["Text"]

print(article)
```

### Step 2: Analyze the Article

```python
analysis = newsbot2.comprehensive_analysis(article)
```

### Step 3: View the Results

```python
print(analysis)
```

The integrated analysis provides up to eight analytical outputs:

- News classification.
- Sentiment analysis.
- Named entity extraction.
- Topic identification.
- Text summarization.
- Content enhancement.
- Language analysis.
- Related article retrieval.

Users can also examine individual results.

For example:

```python
print(analysis["classification"])
print(analysis["sentiment"])
print(analysis["summary"])
```

## 9. Understanding Classification Results

NewsBot automatically predicts the most appropriate category for an article.

Classification results include:

- Predicted news category.
- Prediction confidence.
- Alternative category predictions.

For example, an article discussing software innovation may be classified as technology.

Confidence scores indicate the model's estimated certainty. A high confidence score does not guarantee that a prediction is correct.

The evaluated classification model achieved 95.83% accuracy on 288 testing articles.

## 10. Understanding Sentiment Analysis

Sentiment analysis helps users understand the emotional tone of news content.

| Sentiment | Meaning |
|---|---|
| Positive | Favorable, optimistic, or encouraging language |
| Neutral | Primarily factual or balanced language |
| Negative | Unfavorable, critical, or concerning language |

Potential applications include monitoring business coverage, exploring political reporting, and comparing news categories.

Sentiment results describe the language of an article and do not necessarily represent public opinion or the author's personal beliefs.

## 11. Exploring Topics

Topic discovery identifies common themes across collections of news articles.

NewsBot 2.0 uses Latent Dirichlet Allocation (LDA) to discover five statistical topics within the reference dataset.

Users can explore topic-related information to:

- Identify recurring themes.
- Discover relationships between articles.
- Explore common vocabulary.
- Understand broader patterns in news coverage.

Discovered topics may differ from predefined news categories because topic modeling identifies patterns automatically.

## 12. Using Text Summarization

NewsBot 2.0 supports different summarization approaches.

### Extractive Summarization

Selects important sentences directly from the original article.

### Abstractive Summarization

Generates a shorter representation of the article using a language generation model.

### Balanced Summarization

Provides a configurable summarization approach intended to balance important information and conciseness.

To view an article summary:

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["summary"])
```

Summarization helps users review lengthy articles more efficiently.

Generated summaries should always be compared with the original article when factual accuracy is important.

## 13. Finding Related Articles

Semantic search allows NewsBot to identify articles with similar contextual meanings.

Unlike traditional keyword searches, semantic retrieval uses text representations to identify relationships between articles.

To retrieve related articles:

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["related_articles"])
```

This feature can support:

- Academic research.
- News discovery.
- Media monitoring.
- Comparative content analysis.
- Exploration of related stories.

## 14. Using Entity Mapping

Entity mapping identifies important named entities within news articles.

Examples of entities include:

- People.
- Organizations.
- Countries and cities.
- Dates.
- Monetary values.

To view extracted entities:

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["entities"])
```

Entity mapping helps users identify important participants, organizations, and locations mentioned in news coverage.

Automatically identified relationships should be reviewed before drawing conclusions.

## 15. Using Multilingual Intelligence

NewsBot 2.0 includes multilingual processing capabilities designed to improve access to content written in different languages.

Available capabilities include:

- Automatic language detection.
- Translation integration.
- Cross-lingual content analysis.
- Cultural context exploration.

To examine integrated language analysis:

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["language"])
```

Translation quality and cultural interpretation may vary depending on the language, article content, and available models or services.

Users should verify important translations with reliable language resources or qualified human reviewers.

## 16. Using Content Enhancement

Content enhancement provides additional information extracted from an article.

This may include:

- Important claims.
- Statistical information.
- Contextual details.
- Relevant analytical insights.

To view content enhancement results:

```python
analysis = newsbot2.comprehensive_analysis(article)

print(analysis["enhancements"])
```

Content enhancement supports deeper exploration but does not independently verify whether extracted claims are true.

## 17. Processing Multiple Articles

NewsBot 2.0 supports batch processing for users who need to analyze several articles.

Example:

```python
articles = newsbot2.articles["Text"].head(5).tolist()

results = newsbot2.batch_analysis(articles)

for result in results:
    print(result["status"])
```

Batch processing is useful for comparing articles, reviewing multiple stories, and conducting larger analytical tasks.

Large workloads may require additional processing time and memory.

## 18. Managing Conversations

NewsBot 2.0 supports contextual conversational interactions and follow-up requests.

Users can continue exploring a topic through related questions.

To begin a new conversation and clear the existing context:

```python
newsbot2.conversation.reset_conversation()
```

Resetting the conversation is recommended when switching to an unrelated topic or starting a new demonstration.

## 19. Understanding System Performance

NewsBot 2.0 was evaluated using classification metrics, functional tests, and component-level performance assessments.

| Performance Indicator | Result |
|---|---:|
| Classification accuracy | 95.83% |
| Macro precision | 95.80% |
| Macro recall | 95.21% |
| Macro F1-score | 95.43% |
| Functional tests passed | 44 out of 44 |
| Functional test pass rate | 100% |
| Integrated NLP components | 9 |
| Reference articles | 1,440 |
| Successful article analysis operations | 8 out of 8 |

These results demonstrate strong classification performance and successful execution of the implemented functional tests.

They do not guarantee perfect accuracy, complete factual consistency, or reliability under every real-world condition.

## 20. Practical Use Cases

### Academic Research

Students can identify topics, summarize articles, and compare news categories to support research assignments.

### Business Intelligence

Business analysts can explore company-related coverage, identify important entities, and examine sentiment patterns.

### Journalism

Journalists can discover related articles, review summaries, and identify recurring themes within available news collections.

### Media Monitoring

Organizations can analyze how different subjects are represented across news articles.

### Multilingual Content Exploration

Users can explore language detection and translation capabilities to support access to foreign-language content.

### Personal News Discovery

Individuals can retrieve articles of interest and generate summaries to reduce the time spent reviewing lengthy content.

These scenarios represent potential applications of the system rather than independently validated commercial deployments.

## 21. Troubleshooting Common Problems

| Problem | Solution |
|---|---|
| NewsBot does not initialize | Run the notebook setup and initialization cells. |
| Dataset is unavailable | Upload the required BBC dataset and verify its path. |
| Query returns no relevant articles | Try a different category or simplify the request. |
| Response is not relevant | Use a clearer and more specific query. |
| Summary takes too long | Enable GPU acceleration if available. |
| Translation fails | Check internet connectivity and retry later. |
| Previous conversation affects results | Reset the conversation context. |
| Notebook displays a NameError | Run all prerequisite cells in order. |
| Google Colab disconnects | Reconnect and restore the required environment. |
| Results are incomplete | Inspect the component execution status and error information. |

For additional installation problems, refer to INSTALLATION_GUIDE.md.

## 22. Tips for Getting Better Results

- Use clear and specific questions.
- Include a news category when possible.
- Specify the desired number of articles.
- Include sentiment preferences when relevant.
- Break complicated requests into smaller questions.
- Reset the conversation when changing topics.
- Review original articles before relying on summaries.
- Verify important claims using independent sources.
- Allow sufficient time for computationally intensive tasks.

### Example of a Broad Query

"Show me news"

### Example of a More Specific Query

"Show me 3 positive technology articles"

Specific queries help the system identify the user's intended category, sentiment, and requested results.

## 23. Known Limitations

Users should understand the following limitations:

- The current system analyzes a prepared BBC news dataset rather than a continuously updated
