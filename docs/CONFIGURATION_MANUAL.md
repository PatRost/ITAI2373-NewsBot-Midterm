# NewsBot 2.0 — Configuration Manual

**Project:** NewsBot Intelligence System 2.0

**Course:** ITAI 2373 — Natural Language Processing

**Environment:** Python and Google Colab

**Development Status:** Functional Academic Prototype

## 1. Introduction

This configuration manual describes the available system settings, customization options, model parameters, resource requirements, and performance optimization techniques for NewsBot Intelligence System 2.0.

The purpose of this document is to help developers and technical users configure the system according to their analytical requirements while maintaining functionality, reliability, and reproducibility.

NewsBot 2.0 uses a modular architecture that allows individual NLP components to be configured and improved independently.

Some settings are available through existing Python attributes and method parameters. Other settings require modification of the corresponding component initialization code.

## 2. Configuration Objectives

The primary configuration objectives are to:

- Maintain reliable system initialization.
- Customize NLP component behavior.
- Optimize computational performance.
- Manage memory and processing resources.
- Configure dataset locations.
- Adjust analytical processing parameters.
- Maintain reproducible evaluation results.
- Protect sensitive configuration information.
- Support future system expansion.

## 3. System Configuration Architecture

NewsBot 2.0 uses an integrated system class named:

`NewsBot2IntegratedSystem`

The integrated system receives a configuration object during initialization and reuses the NLP components initialized in earlier notebook sections.

The architecture follows this general configuration workflow:

```text
Runtime Environment
        |
Dataset Configuration
        |
Individual NLP Component Settings
        |
System Integration
        |
Performance and Cache Settings
        |
Testing and Evaluation
```

The integrated system stores the supplied configuration object through its `config` attribute.

However, not every component parameter is controlled automatically through a centralized configuration object. Several settings are defined directly within individual component classes or notebook initialization cells.

Developers should review the relevant component implementation before changing model parameters.

## 4. Default Reference Configuration

The following table summarizes the configuration associated with the evaluated NewsBot 2.0 implementation.

| Configuration Parameter | Reference Value |
|---|---|
| Execution environment | Google Colab |
| Programming language | Python |
| Prepared reference dataset | 1,440 articles |
| Training dataset | 1,152 articles |
| Testing dataset | 288 articles |
| Training proportion | 80% |
| Testing proportion | 20% |
| Supported news categories | 5 |
| LDA topics | 5 |
| Topic vocabulary features | 5,000 |
| Topic evaluation words per topic | 10 |
| Integrated NLP components | 9 |
| Comprehensive analysis operations | 8 |
| Integrated cache capacity | 100 entries |
| Related articles per comprehensive analysis | 5 |
| Summarization evaluation sample | 10 articles |
| Conversational evaluation sample | 10 queries |
| Functional tests | 44 |
| Performance benchmarks | 8 |

These settings provide a reference for reproducing the documented evaluation results.

Changing model parameters or dataset configurations may produce different results.

## 5. Runtime Environment Configuration

### 5.1 Recommended Environment

Google Colab is the recommended execution environment because it provides:

- Cloud-based Python execution.
- Dependency installation.
- Interactive notebook development.
- CPU and optional GPU resources.
- Data visualization support.
- Temporary file storage.

### 5.2 CPU Configuration

CPU execution is suitable for many system operations, including:

- Dataset preprocessing.
- Traditional machine learning classification.
- Topic modeling.
- Sentiment analysis.
- Conversational intent classification.
- Dataset reporting.

CPU execution may require additional processing time for transformer-based models.

### 5.3 GPU Configuration

GPU acceleration may improve computational performance for supported neural NLP models.

To enable GPU acceleration in Google Colab:

1. Open the project notebook.
2. Select Runtime.
3. Select Change runtime type.
4. Choose an available GPU hardware accelerator.
5. Save the configuration.
6. Execute the notebook initialization cells again.

GPU availability depends on the Google Colab environment.

Selecting a GPU runtime does not automatically move every model to the GPU. Individual models must support and be configured for GPU execution.

### 5.4 Hardware Verification

The following code checks whether PyTorch can access a CUDA-compatible GPU.

```python
import torch

print("GPU available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU name:", torch.cuda.get_device_name(0))
else:
    print("CPU execution available")
```

This diagnostic does not change the system configuration.

## 6. Dataset Configuration

### 6.1 Dataset Source

NewsBot 2.0 uses the BBC News Classification dataset.

Dataset source:

https://www.kaggle.com/competitions/learn-ai-bbc/data

### 6.2 Expected Dataset Structure

The original labeled dataset includes the following principal fields:

| Field | Description |
|---|---|
| ArticleId | Unique article identifier |
| Text | Original article content |
| Category | Assigned news category |

The prepared integrated dataset also includes sentiment-related fields.

| Additional Field | Description |
|---|---|
| Compound | Numerical sentiment score |
| Sentiment | Assigned sentiment category |

### 6.3 Dataset File Location

The dataset file path must correspond to the actual file uploaded into the execution environment.

For example:

```python
import pandas as pd

dataset_path = "/content/BBC_News_Train.csv"

df = pd.read_csv(dataset_path)
```

The filename above is illustrative. Developers must use the actual uploaded filename and preserve the preprocessing steps implemented in the project notebook.

### 6.4 Dataset Validation

Before initializing the NLP components, verify the required dataset fields.

```python
required_columns = [
    "ArticleId",
    "Text",
    "Category"
]

missing_columns = [
    column
    for column in required_columns
    if column not in df.columns
]

if missing_columns:
    print("Missing columns:", missing_columns)
else:
    print("Required dataset columns are available.")
```

### 6.5 Supported Categories

The evaluated classifier supports five categories:

- business
- entertainment
- politics
- sport
- tech

Adding new categories requires updating the labeled training dataset, retraining the classifier, and repeating the classification evaluation.

Simply adding a new category name does not extend the trained model's classification capabilities.

### 6.6 Dataset Expansion

Larger datasets may improve analytical coverage but can also increase:

- Model training time.
- Memory consumption.
- Embedding generation time.
- Storage requirements.
- Topic modeling complexity.

Dataset expansion should be accompanied by additional performance and quality evaluation.

## 7. Classification Configuration

### 7.1 Training and Testing Configuration

The reference classification evaluation uses an 80/20 training and testing partition.

| Parameter | Reference Value |
|---|---:|
| Training proportion | 0.80 |
| Testing proportion | 0.20 |
| Training samples | 1,152 |
| Testing samples | 288 |

Developers may experiment with alternative dataset partitions during model development.

However, the original partition should be preserved when reproducing the documented classification results.

### 7.2 Classification Customization

Potential classification customization options include:

- Text preprocessing.
- Feature extraction.
- Vocabulary size.
- Model selection.
- Model hyperparameters.
- Training dataset composition.
- Class balancing.
- Confidence calibration.

These settings must be modified within the classification component's training and initialization code.

### 7.3 Prediction Confidence

The classifier provides confidence information through its prediction interface.

```python
article = newsbot2.articles.iloc[0]["Text"]

prediction = classifier.predict_with_confidence(
    article
)

print(prediction)
```

The prediction output includes the primary category, confidence score, and alternative category predictions.

### 7.4 Optional Confidence Threshold

Developers may introduce a confidence threshold to flag predictions that require human review.

The following example illustrates an optional application-level customization.

```python
confidence_threshold = 0.70

prediction = classifier.predict_with_confidence(
    article
)

if prediction["confidence"] < confidence_threshold:
    print("Human review recommended.")
else:
    print("Predicted category:",
          prediction["primary_category"])
```

The threshold of 0.70 is an illustrative configuration choice, not an independently optimized threshold.

This example does not modify the trained classifier or its existing prediction behavior.

### 7.5 Reference Classification Performance

| Metric | Evaluated Result |
|---|---:|
| Accuracy | 95.83% |
| Macro F1-score | 95.43% |
| Weighted F1-score | 95.79% |
| Mean confidence | 81.48% |
| Expected Calibration Error | 0.153419 |

Classification changes should be evaluated against these reference results.

## 8. Topic Modeling Configuration

### 8.1 Reference LDA Configuration

NewsBot 2.0 uses Latent Dirichlet Allocation for topic discovery.

| Parameter | Reference Value |
|---|---:|
| Number of topics | 5 |
| Vocabulary features | 5,000 |
| Reference documents | 1,440 |
| Top words per topic evaluation | 10 |

### 8.2 Topic Configuration Options

Potential customization options include:

| Parameter | Purpose |
|---|---|
| Number of topics | Controls the number of discovered themes |
| Maximum vocabulary size | Controls the number of text features |
| Minimum document frequency | Removes infrequently occurring words |
| Maximum document frequency | Removes excessively common words |
| Stop-word configuration | Removes words with limited analytical value |
| Maximum iterations | Controls model optimization effort |
| Random state | Supports reproducibility |

Changing the number of topics or vocabulary configuration requires rebuilding the corresponding document representation and retraining the topic model.

### 8.3 Topic Configuration Inspection

The current topic configuration can be inspected using:

```python
print("Number of topics:",
      topic_engine.n_topics)

print("Document matrix shape:",
      topic_engine.document_matrix.shape)

print("Vocabulary size:",
      len(topic_engine.feature_names))

print("LDA model parameters:")

print(topic_engine.model.get_params())
```

### 8.4 Topic Optimization Recommendations

Developers may experiment with different topic counts, vocabulary sizes, and additional stop words.

Frequently occurring words such as "said" may provide limited value for distinguishing news topics.

Removing such words could improve topic separation, but the effect should be measured rather than assumed.

### 8.5 Reference Topic Evaluation

| Metric | Evaluated Result |
|---|---:|
| NPMI coherence | 0.131883 |
| Topic diversity | 0.740000 |
| Topic stability | 0.654337 |

Topic model customization should consider coherence, diversity, stability, and human interpretability together.

## 9. Sentiment Analysis Configuration

### 9.1 Supported Sentiment Categories

The sentiment analysis component supports:

- Positive.
- Negative.
- Neutral.

### 9.2 Sentiment Customization

Potential sentiment configuration options include:

- Sentiment classification thresholds.
- Text preprocessing.
- Domain-specific vocabulary.
- Sentiment model selection.
- Handling of ambiguous language.
- Multilingual sentiment processing.

Threshold changes should be made within the sentiment component implementation and evaluated against labeled sentiment examples.

### 9.3 Temporal Analysis Configuration

Historical sentiment analysis requires publication dates or another suitable time field.

The current prepared BBC dataset does not include publication dates.

Future temporal analysis would require:

- A valid publication date field.
- Date parsing.
- Time interval configuration.
- Chronological grouping.
- Appropriate visualization methods.

Adding temporal analysis requires additional data and implementation rather than a simple configuration change.

## 10. Entity Mapping Configuration

### 10.1 Entity Recognition

The entity mapping component identifies important entities within article text.

Potential entity categories include:

- People.
- Organizations.
- Locations.
- Dates.
- Monetary values.
- Other supported entity types.

### 10.2 Customization Options

Potential entity configuration options include:

- NLP model selection.
- Supported entity categories.
- Entity filtering.
- Duplicate entity handling.
- Relationship extraction rules.
- Knowledge graph visualization settings.

These options depend on the underlying entity recognition model and component implementation.

### 10.3 Optimization Recommendations

Developers should evaluate whether extracted entities and relationships accurately represent the source article.

Removing irrelevant entities may improve readability, but excessive filtering may remove useful information.

Formal entity-level precision, recall, and F1-score evaluation is recommended before production use.

## 11. Summarization Configuration

### 11.1 Supported Summarization Approaches

NewsBot 2.0 supports:

- Extractive summarization.
- Abstractive summarization.
- Balanced summarization.

### 11.2 Extractive Summary Length

The number of selected sentences can be customized through the extractive summarization method.

```python
article = newsbot2.articles.iloc[0]["Text"]

summary = summarizer.extractive_summary(
    article,
    num_sentences=4
)

print(summary)
```

Developers may increase or decrease the requested number of sentences depending on the desired level of detail.

### 11.3 Abstractive Summary Length

The abstractive summarization method provides a maximum token parameter.

```python
summary = summarizer.abstractive_summary(
    article,
    max_tokens=100
)

print(summary)
```

The maximum token setting controls the requested generation limit rather than guaranteeing an exact number of words.

### 11.4 Balanced Summarization

The balanced summarization interface can be accessed using:

```python
summary = summarizer.summarize_article(
    article,
    summary_type="balanced"
)

print(summary)
```

### 11.5 Suggested Summary Configurations

| Use Case | Suggested Starting Configuration |
|---|---|
| Quick article overview | 2 extractive sentences |
| General article review | 4 extractive sentences |
| Detailed article review | 6 extractive sentences |
| Short generated summary | 60 maximum tokens |
| Standard generated summary | 100 maximum tokens |
| Extended generated summary | 150 maximum tokens |

These are suggested experimental settings, not separately validated performance configurations.

Actual output length depends on article content, model behavior, and generation constraints.

### 11.6 Reference Summarization Results

| Metric | Evaluated Result |
|---|---:|
| Average summary-to-source word ratio | 0.120760 |
| Average summary length reduction | 87.92% |
| Average lexical coverage | 18.31% |

Changes to summarization settings should be evaluated for readability, information coverage, factual consistency, and processing time.

## 12. Semantic Search Configuration

### 12.1 Semantic Retrieval

The semantic search component retrieves related articles based on contextual similarity.

Potential configuration options include:

- Embedding model selection.
- Number of returned articles.
- Similarity thresholds.
- Search ranking methods.
- Embedding generation batch size.

### 12.2 Related Article Limit

The integrated comprehensive analysis method currently requests five related articles.

This value is specified in the integrated implementation through:

```python
top_k=5
```

Changing this setting requires modifying the relevant semantic retrieval call in Section 6.

The current comprehensive analysis interface does not expose `top_k` as a direct user-facing parameter.

### 12.3 Suggested Retrieval Limits

| Use Case | Suggested Result Count |
|---|---:|
| Quick exploration | 3 |
| Standard exploration | 5 |
| Extended research | 10 |
| Detailed document discovery | 20 |

Increasing the number of retrieved articles may improve discovery coverage but can also introduce less relevant results.

### 12.4 Embedding Model Changes

Changing the embedding model generally requires regenerating the reference document embeddings.

Previously generated embeddings should not be combined with embeddings from incompatible models.

Formal retrieval evaluation should be performed after significant changes.

## 13. Content Enhancement Configuration

The content enhancement component provides additional contextual information associated with article text.

Potential customization options include:

- Claim extraction rules.
- Numerical information extraction.
- Contextual information filtering.
- Output formatting.
- Information selection thresholds.

Changes should be evaluated against representative articles.

Content enhancement results must not be interpreted as independently verified facts.

## 14. Multilingual Intelligence Configuration

### 14.1 Multilingual Processing

The multilingual component supports language detection, translation integration, and cross-lingual content exploration.

### 14.2 Configuration Considerations

Potential multilingual configuration options include:

- Source language.
- Target language.
- Supported language combinations.
- Translation service selection.
- Language detection model.
- Cross-lingual representation models.

The availability of these options depends on the implemented methods and underlying services.

### 14.3 Language Detection Example

```python
text = """
L'intelligence artificielle transforme
la manière dont nous analysons les informations.
"""

result = newsbot2.comprehensive_analysis(text)

print(result["language"])
```

### 14.4 Translation Reliability

Translation functionality may depend on internet connectivity and external service availability.

Developers should account for:

- Temporary network failures.
- Service rate limits.
- Unsupported languages.
- Translation quality limitations.
- Privacy requirements.

Formal multilingual quality evaluation is recommended before relying on translated content for important decisions.

## 15. Conversational Interface Configuration

### 15.1 Supported Query Types

The conversational interface supports defined analytical interaction types, including:

- Article search.
- Sentiment-related analysis.
- Category comparisons.
- Contextual follow-up interactions.

### 15.2 Configuring Search Requests

Users can specify article categories, sentiment preferences, and requested result counts through natural language.

```python
result = newsbot2.query_interface(
    "Show me 3 positive technology articles"
)

print(result["response"])
```

A different result count can be requested by changing the query.

```python
result = newsbot2.query_interface(
    "Show me 5 business articles"
)

print(result["response"])
```

### 15.3 Conversation Context Management

Conversation context can be reset before beginning a new interaction.

```python
newsbot2.conversation.reset_conversation()
```

Resetting conversation context is recommended when:

- Beginning a new demonstration.
- Changing analytical topics.
- Running independent query tests.
- Evaluating reproducibility.

### 15.4 Conversational Optimization

Potential improvements include:

- Expanded intent recognition patterns.
- Improved query entity extraction.
- Additional supported query types.
- Enhanced context management.
- Improved follow-up handling.
- More flexible natural language understanding.

### 15.5 Reference Conversational Performance

| Metric | Evaluated Result |
|---|---:|
| Controlled queries | 10 |
| Intent recognition accuracy | 100% |
| Task completion rate | 100% |
| Average response time | 0.018279 seconds |

These results apply to the controlled evaluation scenarios and do not establish unrestricted conversational accuracy.

## 16. Integrated System Configuration

### 16.1 System Initialization

The integrated system reuses previously initialized NLP components.

The initialization interface is:

```python
newsbot2 = NewsBot2IntegratedSystem(
    existing_config
)
```

The required component initialization cells must be executed before creating the integrated system.

The configuration object alone does not automatically train or initialize every NLP model.

### 16.2 Component Availability

Developers can inspect the integrated component status using:

```python
display(newsbot2.component_status)
```

The expected reference implementation contains nine available components.

### 16.3 Reference Dataset Inspection

```python
print("Reference articles:",
      len(newsbot2.articles))

print("Available columns:",
      newsbot2.articles.columns.tolist())
```

### 16.4 Comprehensive Analysis

```python
article = newsbot2.articles.iloc[0]["Text"]

result = newsbot2.comprehensive_analysis(
    article
)

print(result)
```

The integrated analysis attempts eight analytical operations.

### 16.5 Component Configuration Changes

When changing an individual component:

1. Update the relevant component configuration.
2. Reinitialize or retrain the component when required.
3. Reinitialize the integrated system.
4. Clear outdated cached results.
5. Repeat functional testing.
6. Repeat the affected quality evaluation.

This process helps maintain consistency between component settings and integrated system behavior.

## 17. Cache Configuration

### 17.1 Default Cache Capacity

The integrated system initializes its cache capacity to 100 entries.

```python
print("Current cache limit:",
      newsbot2.cache_limit)
```

### 17.2 Changing Cache Capacity

The cache capacity can be adjusted through the existing system attribute.

```python
newsbot2.cache.clear()

newsbot2.cache_limit = 200

print("Updated cache limit:",
      newsbot2.cache_limit)
```

This example changes the capacity to 200 entries.

Cache capacity should remain a positive integer.

Clearing the existing cache before changing its capacity helps avoid retaining outdated results or entries that exceed a newly reduced limit.

### 17.3 Suggested Cache Settings

| Environment | Suggested Starting Capacity |
|---|---:|
| Limited-memory testing | 25 |
| Small demonstrations | 50 |
| Reference implementation | 100 |
| Repeated analytical workloads | 200 |

These are suggested configuration values. Memory requirements should be measured for the intended workload.

### 17.4 Clearing Cached Results

```python
newsbot2.cache.clear()

print("Cached entries:",
      len(newsbot2.cache))
```

Clearing the cache is recommended after changing model parameters or analytical behavior.

### 17.5 Cache Monitoring

```python
print("Cache entries:",
      len(newsbot2.cache))

print("Cache hits:",
      newsbot2.cache_hits)

print("Total requests:",
      newsbot2.total_requests)
```

### 17.6 Cache Hit Rate

```python
if newsbot2.total_requests > 0:

    cache_hit_rate = (
        newsbot2.cache_hits
        / newsbot2.total_requests
    ) * 100

    print(
        f"Cache hit rate: {cache_hit_rate:.2f}%"
    )
else:
    print("No requests recorded.")
```

Clearing cached entries does not automatically reset historical request counters.

### 17.7 Reference Cache Performance

The evaluated repeated article request completed in approximately 0.000016 seconds.

This benchmark measures retrieval of a previously cached analysis result rather than execution of a new comprehensive article analysis.

## 18. Batch Processing Configuration

### 18.1 Standard Batch Analysis

The integrated system supports analysis of multiple articles.

```python
articles = (
    newsbot2.articles["Text"]
    .head(5)
    .tolist()
)

results = newsbot2.batch_analysis(
    articles
)

print(results)
```

### 18.2 Configurable Batch Size

The number of articles submitted to the batch interface can be controlled by selecting a smaller or larger collection.

```python
batch_size = 5

articles = (
    newsbot2.articles["Text"]
    .head(batch_size)
    .tolist()
)

results = newsbot2.batch_analysis(
    articles
)
```

### 18.3 Suggested Workload Sizes

| Workload | Suggested Starting Size |
|---|---:|
| Initial functionality check | 1 article |
| Small demonstration | 5 articles |
| Extended experiment | 10 articles |
| Larger workload testing | 25 articles |

Only the reference five-article demonstration is established by the documented integration results.

Larger workload sizes should be tested gradually while monitoring processing time and memory consumption.

### 18.4 Batch Processing Recommendations

- Start with small article collections.
- Monitor available memory.
- Avoid unnecessary repeated model initialization.
- Preserve intermediate results.
- Increase workload sizes gradually.
- Record execution times.
- Review component-level failures.

## 19. Performance Monitoring Configuration

### 19.1 Integrated Performance Reporting

The integrated system provides a performance reporting interface.

```python
performance = (
    newsbot2.get_performance_report()
)

print(performance)
```

### 19.2 Performance Logs

Developers can inspect available performance and error logs.

```python
print("Performance log entries:",
      len(newsbot2.performance_log))

print("Error log entries:",
      len(newsbot2.error_log))
```

### 19.3 Execution Time Monitoring

Individual operations can be measured using Python timing utilities.

```python
import time

start_time = time.perf_counter()

result = newsbot2.query_interface(
    "Show me 5 business articles"
)

elapsed_time = (
    time.perf_counter() - start_time
)

print(
    f"Execution time: {elapsed_time:.6f} seconds"
)
```

### 19.4 Reference Performance Benchmarks

| Benchmark | Execution Time |
|---|---:|
| Business article retrieval | 0.030800 seconds |
| Technology article retrieval | 0.031900 seconds |
| Sport article retrieval | 0.032000 seconds |
| Entertainment article retrieval | 0.033100 seconds |
| Politics article retrieval | 0.030300 seconds |
| Cached article analysis | 0.000016 seconds |
| Four concurrent read-only requests | 0.000800 seconds |
| Full dataset reporting | 0.069500 seconds |

All eight recorded benchmarks completed successfully.

These results were measured under controlled notebook conditions.

Full dataset reporting does not represent complete neural analysis of all 1,440 articles.

The concurrent benchmark does not establish thread safety for every system component.

## 20. Evaluation Configuration

### 20.1 Classification Evaluation

The reference evaluation uses 288 held-out testing articles.

The testing partition should remain unchanged when comparing model configurations against the original evaluation.

### 20.2 Topic Modeling Evaluation

The topic evaluation uses:

- 1,440 reference documents.
- Five topics.
- Ten important words per topic.
- Independent model initializations using random seeds of 42 and 123.

### 20.3 Summarization Evaluation

The reference summarization evaluation uses ten articles, with two articles selected from each supported category.

Developers may expand the sample size for additional evaluation.

### 20.4 Conversational Evaluation

The reference conversational evaluation uses ten controlled queries.

Future evaluation configurations should include more diverse and challenging requests.

### 20.5 Functional Testing

The reference testing framework contains 44 tests across four testing groups.

After changing system configuration, developers should rerun the relevant tests and compare results against the original 44/44 passing result.

### 20.6 Reproducibility

Developers should document:

- Dataset versions.
- Training and testing partitions.
- Model parameters.
- Random seeds.
- Dependency versions.
- Runtime hardware.
- Evaluation sample sizes.
- Configuration changes.

Changing multiple parameters simultaneously may make it difficult to determine which modification caused a performance difference.

## 21. File and Output Configuration

### 21.1 Testing Output Directory

The testing framework stores generated artifacts under:

`data/results/`

### 21.2 Evaluation Output Directory

The evaluation framework stores generated evaluation artifacts under:

`data/results/evaluation/`

### 21.3 Directory Creation

The following code creates the required directories when they do not already exist.

```python
from pathlib import Path

Path("data/results").mkdir(
    parents=True,
    exist_ok=True
)

Path("data/results/evaluation").mkdir(
    parents=True,
    exist_ok=True
)
```

### 21.4 Output Preservation

Google Colab runtime storage is temporary.

Important evaluation reports, generated figures, CSV files, and JSON files should be downloaded or transferred to an appropriate persistent storage location before ending the runtime session.

## 22. Dependency Configuration

NewsBot 2.0 depends on Python libraries and pretrained NLP resources.

Major library categories include:

| Library | Purpose |
|---|---|
| Pandas | Dataset management |
| NumPy | Numerical processing |
| Scikit-learn | Machine learning and evaluation |
| NLTK | NLP utilities |
| spaCy | Language processing and entity recognition |
| Transformers | Pretrained language models |
| PyTorch | Neural model execution |
| Sentence Transformers | Semantic text representations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific computation |

The exact dependency list and compatible versions should be verified against the final notebook installation cells.

### 22.1 Dependency Version Inspection

```python
from importlib.metadata import version
from importlib.metadata import PackageNotFoundError

packages = [
    "pandas",
    "numpy",
    "scikit-learn",
    "nltk",
    "spacy",
    "transformers",
    "torch",
    "sentence-transformers",
    "matplotlib",
    "seaborn",
    "scipy"
]

for package in packages:

    try:
        print(package, version(package))

    except PackageNotFoundError:
        print(package, "Not installed")
```

Recording dependency versions supports reproducibility and troubleshooting.

## 23. Security and API Configuration

Some external services may require authentication credentials or additional configuration.

Developers should follow secure credential management practices.

### 23.1 Security Recommendations

- Never hard-code private API keys.
- Never upload credentials to GitHub.
- Use environment variables or secure secret storage.
- Avoid processing confidential information without authorization.
- Review external service privacy policies.
- Review dataset and model licensing requirements.
- Remove sensitive information from logs.

### 23.2 Optional Environment Variable Configuration

The following example demonstrates a general approach for retrieving an environment variable.

```python
import os

api_key = os.getenv("NEWSBOT_API_KEY")

if api_key:
    print("Optional API credential is available.")
else:
    print("Optional API credential is not configured.")
```

This is an illustrative security pattern for future authenticated integrations.

It does not establish that the current NewsBot implementation requires an API key named `NEWSBOT_API_KEY`.

## 24. Performance Optimization Strategies

### 24.1 Model Reuse

Initialize computationally expensive models once and reuse them across multiple analytical requests.

### 24.2 Caching

Reuse previously generated analysis results when identical article content is submitted.

### 24.3 Controlled Batch Processing

Process manageable article collections rather than submitting excessively large workloads.

### 24.4 Vocabulary Optimization

Adjust text preprocessing and vocabulary settings to balance analytical quality and computational requirements.

### 24.5 GPU Acceleration

Use supported GPU resources for computationally intensive neural operations when available.

### 24.6 Dataset Management

Avoid unnecessary duplication of large datasets and embedding matrices.

### 24.7 Efficient Evaluation

Use controlled evaluation samples during development while preserving comprehensive evaluation for final validation.

### 24.8 Monitoring

Record processing times, component failures, cache behavior, and resource-related issues.

### 24.9 Quality Preservation

Performance improvements should not come at the expense of unacceptable reductions in analytical accuracy, factual consistency, or system reliability.

## 25. Configuration Profiles

The following profiles provide suggested starting configurations for different use cases.

They are recommendations rather than implemented named configuration presets.

| Setting | Lightweight | Reference | Extended Research |
|---|---:|---:|---:|
| Cache capacity | 25 | 100 | 200 |
| Articles submitted per batch | 1–3 | 5 | 10–25 |
| Requested search results | 3 | 5 | 10 |
| Extractive summary sentences | 2 | 4 | 6 |
| Abstractive maximum tokens | 60 | 100 | 150 |
| Topic count | 5 | 5 | 5–10 |

The reference profile combines the established integrated cache and retrieval settings with standard component usage examples.

Extended research configurations require additional resource monitoring and evaluation.

Changing the topic count requires retraining the topic model.

Changing the integrated related-article retrieval limit requires modifying its corresponding implementation call.

## 26. Configuration Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Dataset cannot be loaded | Incorrect file path | Verify the uploaded filename |
| Component unavailable | Initialization cell not executed | Run prerequisite cells |
| GPU unavailable | Runtime allocation or hardware limitation | Verify runtime settings |
| Slow summarization | Limited computational resources | Reduce workload or generation length |
| Out-of-memory error | Excessive processing workload | Reduce batch size |
| Unexpected topic results | Changed vocabulary or model settings | Review configuration and retrain |
| Incorrect category predictions | Dataset or model limitations | Review classification results |
| Outdated analysis results | Cached results from previous settings | Clear the cache |
| Translation failure | External service or network issue | Check connectivity and retry |
| Conversation context confusion | Previous interactions remain active | Reset conversation context |
| Missing evaluation files | Temporary runtime storage | Regenerate or restore saved files |
| Dependency error | Missing or incompatible package | Review installation cells |

## 27. Configuration Change Management

Configuration changes should follow a structured process.

1. Record the original configuration.
2. Identify the intended improvement.
3. Change one parameter or related parameter group.
4. Reinitialize affected components.
5. Clear outdated cached results.
6. Execute functional tests.
7. Measure analytical performance.
8. Compare results with the reference configuration.
9. Document observed improvements or regressions.
10. Preserve the validated configuration.

Developers should avoid replacing the original working configuration without maintaining a recoverable version.

GitHub version control can be used to track experimental changes and preserve stable implementations.

## 28. Configuration Validation Checklist

Before accepting a modified configuration, verify the following:

- [ ] Required dependencies are installed.
- [ ] Dataset files are available.
- [ ] Required dataset columns are present.
- [ ] All nine NLP components initialize successfully.
- [ ] The integrated system initializes successfully.
- [ ] Comprehensive article analysis executes successfully.
- [ ] Batch processing executes successfully.
- [ ] Conversational queries return expected results.
- [ ] Cache settings are valid.
- [ ] Outdated cached results have been cleared.
- [ ] Functional tests have been executed.
- [ ] Relevant quality metrics have been evaluated.
- [ ] Performance results have been recorded.
- [ ] Configuration changes have been documented.
- [ ] Evaluation artifacts have been preserved.
- [ ] Sensitive credentials have not been exposed.

## 29. Configuration Limitations

The current implementation remains a notebook-based academic prototype.

Important configuration limitations include:

- Not all settings are controlled through a centralized configuration object.
- Some changes require editing individual component initialization cells.
- Model changes may require retraining or regeneration of embeddings.
- GPU acceleration depends on model compatibility.
- External services may introduce availability limitations.
- Larger workload configurations have not been comprehensively validated.
- Commercial deployment settings have not been established.
- Formal production security configuration has not been completed.
- Suggested optimization profiles require additional testing.

The reference configuration should be preserved for reproducibility of the documented academic results.

## 30. Future Configuration Improvements

Future development could introduce:

- Centralized YAML or JSON configuration files.
- Environment-specific configuration profiles.
- Automated configuration validation.
- Dynamic model selection.
- Configurable processing thresholds.
- Automatic hardware detection.
- Configurable logging levels.
- Persistent caching.
- Centralized credential management.
- Automated dependency version management.
- Production monitoring configuration.
- Deployment-specific resource limits.

These improvements would simplify maintenance and support future deployment beyond the notebook environment.

## 31. Conclusion

NewsBot Intelligence System 2.0 provides a modular architecture that supports customization of classification, topic modeling, sentiment analysis, entity mapping, summarization, semantic retrieval, multilingual processing, conversational interaction, caching, and batch processing.

The reference configuration achieved 95.83% classification accuracy, a 95.43% macro F1-score, successful completion of all 44 functional tests, and successful integration of nine NLP components.

Careful configuration management, controlled experimentation, performance monitoring, and reproducible evaluation are essential for maintaining system reliability.

This manual provides a foundation for developers to understand existing configuration options, experiment with system settings, and plan future improvements responsibly.

## 32. References and Supporting Documentation

**Project Repository**

https://github.com/PatRost/ITAI2373-NewsBot-Midterm

**BBC News Classification Dataset**

https://www.kaggle.com/competitions/learn-ai-bbc/data

**Google Colab**

https://colab.research.google.com/

**Scikit-learn Documentation**

https://scikit-learn.org/stable/

**PyTorch Documentation**

https://pytorch.org/docs/

**Hugging Face Transformers Documentation**

https://huggingface.co/docs/transformers/

**Related Project Documentation**

- TECHNICAL_DOCUMENTATION.md
- INSTALLATION_GUIDE.md
- API_REFERENCE.md
- USER_GUIDE.md
- TUTORIALS.md
- FAQ.md
- BUSINESS_DOCUMENTATION.md
- EVALUATION_REPORT.md
