# NewsBot Intelligence System 2.0

### Advanced Natural Language Processing and Intelligent News Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)
![NLP](https://img.shields.io/badge/NLP-Advanced-purple)
![Accuracy](https://img.shields.io/badge/Classification_Accuracy-95.83%25-brightgreen)
![Tests](https://img.shields.io/badge/Tests_Passed-44%2F44-brightgreen)
![Components](https://img.shields.io/badge/NLP_Components-9-blue)
![Status](https://img.shields.io/badge/Status-Academic_Prototype-success)

## 1. Project Information

| Information | Details |
|---|---|
| Project | NewsBot Intelligence System 2.0 |
| Course | ITAI 2373 — Natural Language Processing |
| Institution | Houston City College |
| Semester | Fall 2026 |
| Project Type | Final Project |
| Development Environment | Google Colab |
| Programming Language | Python |
| Developer and Contributor | Patrick Rostand Gandjouon Tchassem |
| Development Status | Functional Academic Prototype |

## 2. Project Overview

NewsBot Intelligence System 2.0 is an AI-powered news analysis platform that integrates advanced Natural Language Processing, machine learning, semantic information retrieval, multilingual intelligence, and conversational interaction.

This project extends the original NewsBot Intelligence System developed during the midterm project.

NewsBot 2.0 transforms unstructured news articles into organized, accessible, and meaningful analytical information through a unified system containing nine integrated NLP components.

The platform allows users to classify articles, discover topics, analyze sentiment, identify entities, generate summaries, retrieve related content, explore multilingual information, and interact with the system using natural language queries.

The project demonstrates the practical application of advanced NLP techniques, modular software development, system integration, performance optimization, comprehensive testing, and responsible AI evaluation.

## 3. Project Objectives

The primary objectives of NewsBot 2.0 are to:

- Implement advanced news classification with confidence reporting.
- Discover hidden themes within news collections.
- Analyze article sentiment.
- Extract named entities and contextual relationships.
- Generate extractive and abstractive summaries.
- Implement semantic information retrieval.
- Enhance article content with contextual information.
- Support multilingual intelligence.
- Develop a natural language conversational interface.
- Integrate NLP components into a unified system.
- Implement comprehensive testing and error handling.
- Evaluate system performance using appropriate metrics.
- Provide professional technical, user, and business documentation.

## 4. Key Achievements

| Performance Indicator | Evaluated Result |
|---|---:|
| Classification accuracy | 95.83% |
| Macro precision | 95.80% |
| Macro recall | 95.21% |
| Macro F1-score | 95.43% |
| Weighted F1-score | 95.79% |
| Functional tests passed | 44/44 |
| Functional test pass rate | 100% |
| Integrated NLP components | 9 |
| Successful integrated analysis operations | 8/8 |
| Reference news articles | 1,440 |
| Discovered statistical topics | 5 |
| Topic diversity | 74.00% |
| Topic stability | 65.43% |
| Average summary length reduction | 87.92% |
| Controlled intent recognition accuracy | 100% |
| Controlled task completion rate | 100% |
| Average conversational response time | 18.28 ms |
| Successful performance benchmarks | 8/8 |

These results were obtained under controlled notebook evaluation conditions.

The functional test pass rate and conversational evaluation results do not establish perfect accuracy or reliability under every real-world condition.

## 5. Core Project Modules

NewsBot 2.0 is organized around four major NLP modules.

### Module 1: Advanced Content Analysis

- Advanced news classification.
- Prediction confidence reporting.
- Topic discovery using Latent Dirichlet Allocation.
- Sentiment analysis.
- Named entity recognition.
- Entity mapping and relationship exploration.

### Module 2: Language Understanding and Generation

- Extractive summarization.
- Abstractive summarization.
- Balanced summarization.
- Semantic search.
- Contextual content enhancement.
- Related article retrieval.

### Module 3: Multilingual Intelligence

- Language detection.
- Translation integration.
- Cross-lingual content exploration.
- Multilingual analytical capabilities.

### Module 4: Conversational Interface

- Natural language query processing.
- Intent classification.
- Query entity extraction.
- Article retrieval.
- Analytical requests.
- Category comparisons.
- Conversation context management.
- Follow-up interaction support.

## 6. Integrated NLP Components

| Component | Primary Function |
|---|---|
| News Classification | Predicts article categories and confidence scores |
| Topic Discovery | Identifies recurring themes within news collections |
| Sentiment Analysis | Identifies positive, negative, and neutral sentiment |
| Entity Mapping | Extracts important entities and contextual relationships |
| Text Summarization | Generates concise representations of articles |
| Semantic Search | Retrieves contextually related news articles |
| Content Enhancement | Extracts additional contextual information |
| Multilingual Intelligence | Supports language detection and multilingual exploration |
| Conversational Interface | Enables natural language interaction |

## 7. System Architecture

The system follows a modular architecture that integrates individual NLP components through a unified processing interface.

```mermaid
flowchart TD
    A[User Input or News Article] --> B[NewsBot 2.0 Integrated System]

    B --> C[Advanced Content Analysis]
    B --> D[Language Understanding and Generation]
    B --> E[Multilingual Intelligence]
    B --> F[Conversational Interface]

    C --> C1[Classification]
    C --> C2[Topic Discovery]
    C --> C3[Sentiment Analysis]
    C --> C4[Entity Mapping]

    D --> D1[Summarization]
    D --> D2[Semantic Search]
    D --> D3[Content Enhancement]

    E --> E1[Language Detection and Multilingual Processing]

    F --> F1[Intent Recognition and Query Processing]

    C1 --> G[Structured Analysis Results]
    C2 --> G
    C3 --> G
    C4 --> G
    D1 --> G
    D2 --> G
    D3 --> G
    E1 --> G
    F1 --> G

    G --> H[Reports and User Responses]

    B -.-> I[Caching and Performance Monitoring]
    B -.-> J[Error Handling]
    B -.-> K[Testing and Evaluation]
```

The architecture illustrates the logical organization of the system rather than independently deployed software services.

## 8. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| Google Colab | Development and execution environment |
| Pandas | Dataset preparation and analysis |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning and evaluation |
| NLTK | Natural language processing |
| spaCy | Language processing and entity recognition |
| Hugging Face Transformers | Pretrained NLP models |
| PyTorch | Neural model execution |
| Sentence Transformers | Semantic text embeddings |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific computation |
| GitHub | Version control and project documentation |
| Markdown | Technical and user documentation |

## 9. Dataset Information

NewsBot 2.0 uses the BBC News Classification dataset.

**Dataset source:**

https://www.kaggle.com/competitions/learn-ai-bbc/data

### Prepared Dataset

| Dataset Partition | Number of Articles |
|---|---:|
| Training dataset | 1,152 |
| Testing dataset | 288 |
| Total prepared reference dataset | 1,440 |

### Supported News Categories

- Business
- Entertainment
- Politics
- Sport
- Technology

### Dataset Fields

| Field | Description |
|---|---|
| ArticleId | Unique article identifier |
| Text | Original article content |
| Category | News category |
| Compound | Numerical sentiment score |
| Sentiment | Assigned sentiment category |

The prepared dataset includes sentiment-related fields generated during the analytical workflow.

The current dataset does not include publication dates, limiting chronological and temporal sentiment analysis.

## 10. Project Implementation

The final project notebook is organized into seven major sections.

| Section | Description |
|---|---|
| Section 1 | Project setup and initialization |
| Section 2 | Advanced content analysis |
| Section 3 | Language understanding and generation |
| Section 4 | Multilingual intelligence |
| Section 5 | Conversational interface |
| Section 6 | System integration and testing |
| Section 7 | Evaluation and documentation |

Each section contributes to the development, integration, testing, and evaluation of the complete NewsBot 2.0 system.

## 11. Getting Started

### Step 1: Access the Repository

Clone the project repository:

```bash
git clone https://github.com/PatRost/ITAI2373-NewsBot-Midterm.git

cd ITAI2373-NewsBot-Midterm
```

Alternatively, download the repository files directly from GitHub.

### Step 2: Open Google Colab

Visit:

https://colab.research.google.com/

Open the final NewsBot 2.0 project notebook from the repository.

### Step 3: Configure the Runtime

Select an appropriate Google Colab runtime.

GPU acceleration may be useful for supported transformer-based NLP models.

### Step 4: Install Dependencies

Execute the dependency installation cells provided in the notebook.

Refer to the [Installation Guide](docs/INSTALLATION_GUIDE.md) for additional setup information.

### Step 5: Prepare the Dataset

Download the BBC News Classification dataset and upload the required dataset file into the notebook environment.

Verify that the configured dataset path matches the uploaded filename.

### Step 6: Execute the Notebook

Run the notebook sections sequentially.

The notebook initializes the NLP components, integrates the system, performs functional testing, and generates evaluation results.

### Step 7: Explore the System

After successful initialization, use the integrated system and conversational interface to analyze news content.

## 12. Quick Usage Examples

The following examples assume that the required notebook sections have already been executed and the integrated `newsbot2` object is available.

### Example 1: Comprehensive Article Analysis

```python
article = newsbot2.articles.iloc[0]["Text"]

result = newsbot2.comprehensive_analysis(
    article
)

print(result)
```

The integrated analysis attempts eight analytical operations:

1. Classification.
2. Sentiment analysis.
3. Entity extraction.
4. Topic identification.
5. Summarization.
6. Content enhancement.
7. Language analysis.
8. Related article retrieval.

### Example 2: Analyze Custom Article Text

```python
custom_article = """
Artificial intelligence is transforming
healthcare through automated diagnosis,
medical research, and intelligent systems.
"""

result = newsbot2.comprehensive_analysis(
    custom_article
)

print(result["classification"])
print(result["sentiment"])
print(result["summary"])
```

### Example 3: Conversational News Search

```python
result = newsbot2.query_interface(
    "Show me 3 positive technology articles"
)

print(result["response"])
```

### Example 4: Sentiment Analysis Request

```python
result = newsbot2.query_interface(
    "Analyze sentiment in business"
)

print(result["response"])
```

### Example 5: Compare News Categories

```python
result = newsbot2.query_interface(
    "Compare politics and entertainment"
)

print(result["response"])
```

### Example 6: Batch Article Analysis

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

### Example 7: Language Detection

```python
text = """
L'intelligence artificielle transforme
le monde.
"""

result = newsbot2.comprehensive_analysis(
    text
)

print(result["language"])
```

### Example 8: Performance Monitoring

```python
performance = (
    newsbot2.get_performance_report()
)

print(performance)
```

### Example 9: Reset Conversation Context

```python
newsbot2.conversation.reset_conversation()
```

## 13. Classification Performance

The classification component was evaluated using 288 held-out testing articles.

### Overall Classification Results

| Metric | Result |
|---|---:|
| Accuracy | 95.83% |
| Macro precision | 95.80% |
| Macro recall | 95.21% |
| Macro F1-score | 95.43% |
| Weighted F1-score | 95.79% |
| Correct predictions | 276 |
| Incorrect predictions | 12 |
| Mean prediction confidence | 81.48% |
| Expected Calibration Error | 0.153419 |

### Per-Category Classification Results

| Category | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Business | 92.96% | 98.51% | 95.65% | 67 |
| Entertainment | 92.73% | 96.23% | 94.44% | 53 |
| Politics | 98.08% | 96.23% | 97.14% | 53 |
| Sport | 100.00% | 100.00% | 100.00% | 68 |
| Technology | 95.24% | 85.11% | 89.89% | 47 |

Sport achieved the strongest classification performance, while technology represents the primary opportunity for classification improvement.

The confidence calibration results also indicate opportunities to improve the alignment between predicted confidence and observed accuracy.

## 14. Topic Modeling Results

The LDA model identified five statistical topics across the reference corpus.

| Topic | Inferred Theme | Dominant Articles | NPMI Coherence |
|---|---|---:|---:|
| 0 | Business | 228 | 0.118654 |
| 1 | Technology | 204 | 0.192489 |
| 2 | Sport | 321 | 0.116574 |
| 3 | Politics | 421 | 0.143084 |
| 4 | Entertainment | 266 | 0.088614 |
| Total | Five topics | 1,440 | — |

### Overall Topic Quality

| Metric | Result |
|---|---:|
| Average NPMI coherence | 0.131883 |
| Topic diversity | 74.00% |
| Topic stability | 65.43% |

The discovered themes were inferred from their associated keywords.

The evaluation demonstrates modest positive topic coherence and partial stability across independent model initializations.

Additional preprocessing and topic model optimization could improve these results.

## 15. Summarization Evaluation

The summarization component was evaluated using ten selected news articles.

| Metric | Result |
|---|---:|
| Evaluation articles | 10 |
| Average summary-to-source word ratio | 12.08% |
| Average summary length reduction | 87.92% |
| Average lexical coverage | 18.31% |

The generated summaries retained approximately 12.08% of the original article length on average.

These results demonstrate the ability to generate concise representations of news content.

However, text compression and lexical coverage do not independently establish factual accuracy or semantic completeness.

Formal human evaluation and suitable reference summaries remain necessary for more comprehensive summarization assessment.

## 16. Conversational Evaluation

The conversational interface was evaluated using ten controlled natural language queries.

| Metric | Result |
|---|---:|
| Evaluated queries | 10 |
| Correctly recognized intents | 10 |
| Intent recognition accuracy | 100% |
| Successfully completed tasks | 10 |
| Task completion rate | 100% |
| Average response time | 18.28 milliseconds |

The evaluated scenarios included article search, sentiment analysis requests, and category comparisons.

These results demonstrate successful performance within the controlled evaluation scenarios.

Actual human user satisfaction has not been formally measured.

## 17. Functional Testing

NewsBot 2.0 includes a comprehensive functional testing framework.

### Testing Groups

| Testing Group | Purpose |
|---|---|
| Individual Components | Verifies individual NLP component functionality |
| System Integration | Verifies component interoperability |
| Performance Testing | Evaluates selected computational characteristics |
| Edge Cases | Evaluates invalid inputs and simulated failure conditions |

### Overall Test Results

| Testing Metric | Result |
|---|---:|
| Total tests | 44 |
| Passed tests | 44 |
| Failed tests | 0 |
| Test errors | 0 |
| Functional test pass rate | 100% |

All implemented functional tests passed during the evaluated execution.

Successful functional testing demonstrates that the system satisfied the defined test conditions. It does not guarantee the absence of undiscovered defects.

## 18. Performance Benchmarks

| Benchmark | Execution Time |
|---|---:|
| Business article retrieval | 30.80 ms |
| Technology article retrieval | 31.90 ms |
| Sport article retrieval | 32.00 ms |
| Entertainment article retrieval | 33.10 ms |
| Politics article retrieval | 30.30 ms |
| Average article retrieval benchmark | 31.62 ms |
| Cached article analysis | 0.016 ms |
| Four concurrent read-only requests | 0.80 ms |
| Full dataset reporting | 69.50 ms |

All eight recorded benchmark entries completed successfully.

The cached analysis benchmark measures retrieval of an existing result rather than a new comprehensive analysis.

The full dataset reporting benchmark does not represent complete neural analysis of all 1,440 articles.

Performance may vary depending on hardware, software versions, workload characteristics, and cache state.

## 19. System Optimization

NewsBot 2.0 incorporates several performance-oriented design techniques.

- Reuse of initialized NLP models.
- Modular component architecture.
- Cached article analysis results.
- Configurable cache capacity.
- Batch article processing.
- Structured performance monitoring.
- Component-level error handling.
- Controlled evaluation workloads.
- Efficient information retrieval.

Additional customization and optimization guidance is available in the [Configuration Manual](docs/CONFIGURATION_MANUAL.md).

## 20. Business Applications

NewsBot 2.0 provides a foundation for several potential real-world applications.

| Industry | Potential Application |
|---|---|
| Journalism | Article summarization and editorial research |
| Business Intelligence | Industry and competitor research |
| Marketing | Media sentiment analysis |
| Public Relations | Organizational media coverage analysis |
| Academic Research | Large-scale textual information exploration |
| Education | Practical NLP and machine learning demonstrations |
| International Business | Multilingual information discovery |

The current implementation remains an academic prototype rather than a commercially deployed service.

## 21. Illustrative Business Impact

A hypothetical business scenario involving five analysts and 25,000 articles annually was developed to demonstrate potential economic value.

| Business Indicator | Illustrative Estimate |
|---|---:|
| Annual articles processed | 25,000 |
| Potential processing time reduction | 70% |
| Estimated annual hours saved | 2,916.67 |
| Gross annual labor capacity benefit | $87,500 |
| Estimated first-year implementation cost | $13,000 |
| Estimated net first-year economic benefit | $74,500 |
| Illustrative first-year ROI | 573.08% |
| Simplified payback period | 1.78 months |

These figures are hypothetical business planning estimates.

They are not measured customer savings, actual revenue, or verified commercial outcomes.

Additional details, assumptions, sensitivity analysis, and competitive comparisons are available in the [Business Documentation](docs/BUSINESS_DOCUMENTATION.md).

## 22. Project Documentation

Comprehensive documentation is provided to support technical understanding, system installation, configuration, user interaction, evaluation, and business analysis.

### Technical Documentation

| Document | Description |
|---|---|
| [Technical Documentation](docs/TECHNICAL_DOCUMENTATION.md) | Architecture, implementation, integration, and technical design |
| [Installation Guide](docs/INSTALLATION_GUIDE.md) | Step-by-step installation and setup |
| [API Reference](docs/API_REFERENCE.md) | Python classes, methods, and interfaces |
| [Configuration Manual](docs/CONFIGURATION_MANUAL.md) | Customization, system settings, and optimization |

### User Documentation

| Document | Description |
|---|---|
| [User Guide](docs/USER_GUIDE.md) | Instructions for interacting with NewsBot 2.0 |
| [Tutorials](docs/TUTORIALS.md) | Practical usage examples and learning exercises |
| [FAQ](docs/FAQ.md) | Frequently asked questions and troubleshooting |

### Business and Evaluation Documentation

| Document | Description |
|---|---|
| [Business Documentation](docs/BUSINESS_DOCUMENTATION.md) | Executive overview, business value, ROI, use cases, and competitive analysis |
| [Evaluation Report](docs/EVALUATION_REPORT.md) | Functional testing, performance metrics, limitations, and recommendations |

## 23. Evaluation Artifacts

The notebook generates structured testing and evaluation artifacts.

Testing output directory:

`data/results/`

Evaluation output directory:

`data/results/evaluation/`

These artifacts support reproducibility, performance analysis, and verification of the documented evaluation results.

Generated artifacts may include:

- Functional test results.
- Testing group summaries.
- Performance benchmarks.
- Classification predictions.
- Topic modeling results.
- Summarization evaluation results.
- Conversational evaluation results.
- Consolidated evaluation metrics.
- JSON evaluation reports.
- Classification confusion matrices.
- Confidence calibration visualizations.

Important artifacts should be preserved before disconnecting the Google Colab runtime.

## 24. System Limitations

The current implementation has several important limitations.

- The classification model supports five predefined news categories.
- The reference dataset contains 1,440 prepared articles.
- Publication dates are unavailable.
- Real-time news ingestion is not implemented.
- Confidence calibration requires further improvement.
- Generated summaries may contain factual inaccuracies.
- Formal reference-based ROUGE evaluation remains unavailable.
- Multilingual quality requires additional benchmarking.
- Human user satisfaction has not been formally measured.
- Semantic retrieval requires additional relevance evaluation.
- External services may introduce network dependencies.
- Production-scale reliability and security have not been established.

These limitations provide opportunities for future research and development.

## 25. Responsible AI and Ethical Considerations

NewsBot 2.0 is intended to support human analysis rather than replace professional judgment.

Responsible use requires attention to:

- Dataset and model bias.
- Classification fairness.
- Factual consistency.
- Accurate interpretation of sentiment.
- Translation quality.
- Privacy and confidentiality.
- Intellectual property rights.
- Transparency of automated predictions.
- Human oversight.

Users should verify important generated information against reliable original sources.

## 26. Future Development

Potential future improvements include:

- Real-time news ingestion.
- Expanded news categories.
- Larger and more diverse datasets.
- Improved classification confidence calibration.
- Enhanced topic modeling.
- Human-evaluated summarization.
- Improved multilingual intelligence.
- Multilingual entity recognition evaluation.
- Advanced semantic retrieval evaluation.
- Expanded conversational capabilities.
- Interactive web dashboards.
- Production-oriented API development.
- Persistent storage and caching.
- Enterprise security and monitoring.
- Production-scale deployment.
- Human-centered usability studies.

## 27. Project Contributions

This repository represents the individual implementation and documentation of the NewsBot Intelligence System 2.0 final project.

Individual contributions include work on the development, integration, testing, evaluation, and documentation of advanced NLP capabilities.

The project follows a collaborative academic framework in which team members are responsible for documenting their individual contributions.

Detailed individual and collaborative contributions are recorded in the associated team reflective journal.

## 28. Acknowledgments

This project was developed as part of ITAI 2373 — Natural Language Processing at Houston City College.

Acknowledgment is extended to the course instructor, project team members, open-source software communities, dataset providers, and developers of the NLP libraries and pretrained models used throughout the project.

## 29. References

- BBC News Classification Dataset: https://www.kaggle.com/competitions/learn-ai-bbc/data
- Python: https://www.python.org/
- Google Colab: https://colab.research.google.com/
- Scikit-learn: https://scikit-learn.org/
- Hugging Face: https://huggingface.co/
- PyTorch: https://pytorch.org/
- spaCy: https://spacy.io/
- NLTK: https://www.nltk.org/
- Sentence Transformers: https://www.sbert.net/
- Pandas: https://pandas.pydata.org/

## 30. Conclusion

NewsBot Intelligence System 2.0 demonstrates the successful integration of advanced natural language processing techniques into a unified news intelligence platform.

The system achieved 95.83% classification accuracy, a macro F1-score of 95.43%, successful completion of all 44 functional tests, and successful integration of nine NLP components.

The project combines advanced content analysis, language understanding and generation, multilingual intelligence, and conversational interaction within a modular and extensible architecture.

NewsBot 2.0 represents a functional academic prototype that demonstrates the practical application of NLP technologies and establishes a foundation for future intelligent information analysis systems.

---

**NewsBot Intelligence System 2.0**

**ITAI 2373 — Natural Language Processing**

**Fall 2026 Final Project**

**Developed for academic and research purposes.**
