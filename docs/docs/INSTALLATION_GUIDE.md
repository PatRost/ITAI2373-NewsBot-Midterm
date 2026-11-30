# NewsBot 2.0 — Installation Guide

## 1. Introduction

This guide provides step-by-step instructions for setting up and running the NewsBot Intelligence System 2.0.

NewsBot 2.0 was developed using Python and Google Colab as part of the ITAI 2373 Natural Language Processing final project. It extends the original midterm NewsBot system with advanced NLP capabilities, multilingual intelligence, conversational interaction, and comprehensive performance evaluation.

## 2. System Requirements

### 2.1 Hardware Requirements

- Desktop or laptop computer.
- Stable internet connection.
- Access to Google Colab.
- GPU acceleration recommended for transformer-based models.
- Sufficient available memory for dataset processing and model execution.

### 2.2 Software Requirements

- Google account.
- Modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- GitHub account for repository management.
- Kaggle account if downloading the original dataset.
- Python 3 environment provided by Google Colab.

Google Colab is the recommended execution environment because it provides cloud-based computing resources without requiring a complex local installation.

## 3. Accessing the Project Repository

The NewsBot 2.0 project extends the original midterm GitHub repository.

Repository URL:

https://github.com/PatRost/ITAI2373-NewsBot-Midterm

To access the project:

1. Open the GitHub repository.
2. Locate the NewsBot 2.0 final project notebook.
3. Download the notebook or open it directly through Google Colab.
4. Review the README and technical documentation before running the system.

## 4. Setting Up Google Colab

1. Navigate to https://colab.research.google.com/.
2. Sign in using a Google account.
3. Select File → Open notebook.
4. Select the GitHub or Upload tab.
5. Open the NewsBot 2.0 notebook.
6. Save a copy to Google Drive if necessary.
7. Select Runtime → Change runtime type.
8. Select Python 3 as the runtime.
9. Select a GPU accelerator, such as T4, if available.
10. Save the runtime configuration.

GPU acceleration is recommended for computationally intensive tasks such as transformer-based summarization and semantic embedding generation.

## 5. Installing Required Dependencies

NewsBot 2.0 uses Python libraries for data processing, machine learning, natural language processing, visualization, and system evaluation.

### 5.1 Major Dependencies

| Library | Purpose |
|---|---|
| Pandas | Dataset processing and management |
| NumPy | Numerical computation |
| Scikit-learn | Classification, topic modeling, and evaluation |
| NLTK | Natural language processing and sentiment analysis |
| spaCy | Named entity recognition and linguistic analysis |
| Transformers | Pretrained language models |
| PyTorch | Deep learning model execution |
| Sentence Transformers | Semantic embeddings and similarity analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Scientific computation and evaluation |

### 5.2 Dependency Installation

The NewsBot 2.0 notebook contains setup and initialization cells for installing and importing its required libraries.

Run these cells before executing the remaining sections of the notebook.

Follow the installation commands provided in the notebook to ensure compatibility with the implemented models and components.

If Google Colab requests a runtime restart after installing packages, restart the session and execute the notebook again from the beginning.

### 5.3 NLP Resources and Pretrained Models

Some NLP components require additional language resources and pretrained models.

These may include:

- NLTK linguistic resources.
- spaCy language models.
- Transformer-based summarization models.
- Sentence embedding models.
- Language detection and translation resources.

An internet connection is required when downloading resources that are not already available in the runtime environment.

The initial execution may take longer because pretrained models must be downloaded and initialized.

## 6. Dataset Installation

### 6.1 Dataset Information

NewsBot 2.0 uses the BBC News Classification dataset.

Dataset source:

https://www.kaggle.com/competitions/learn-ai-bbc/data

The dataset contains news articles across five categories:

- Business
- Entertainment
- Politics
- Sport
- Technology

The evaluated NewsBot 2.0 implementation uses 1,440 prepared reference articles.

### 6.2 Downloading the Dataset

If the dataset is not already available in the project environment:

1. Visit the BBC News Classification dataset page on Kaggle.
2. Sign in to your Kaggle account.
3. Accept the competition or dataset access requirements if prompted.
4. Download the available dataset files.
5. Extract the downloaded ZIP archive.
6. Locate the labeled training CSV file.
7. Upload the required dataset file to Google Colab.
8. Ensure the dataset path matches the path configured in the notebook.

### 6.3 Dataset Verification

Before executing the NLP components, verify that the dataset contains the required article text and category information.

The prepared NewsBot 2.0 reference dataset includes the following columns:

| Column | Description |
|---|---|
| ArticleId | Unique article identifier |
| Text | News article content |
| Category | News classification label |
| Compound | Sentiment compound score |
| Sentiment | Assigned sentiment label |

The Compound and Sentiment columns are generated during processing and may not be present in the original dataset.

The classification evaluation uses:

- Training dataset: 1,152 articles.
- Testing dataset: 288 articles.
- Total prepared reference dataset: 1,440 articles.

## 7. Running NewsBot 2.0

The notebook must be executed sequentially because later components depend on earlier initialization and processing steps.

### Step 1: Environment Setup

Run the installation and import cells to prepare the Python environment and required NLP resources.

### Step 2: Dataset Preparation

Load the BBC news dataset, validate the data, and prepare the article text for analysis.

### Step 3: Advanced Content Analysis

Initialize and execute:

- Multi-class news classification.
- Topic modeling.
- Sentiment analysis.
- Named entity recognition and relationship mapping.

### Step 4: Language Understanding and Generation

Initialize and execute:

- Text summarization.
- Semantic search.
- Content enhancement.
- Generated content quality assessment.

### Step 5: Multilingual Intelligence

Initialize the language detection, translation, and cross-lingual processing components.

### Step 6: Conversational Interface

Initialize the natural language query processing and conversation management components.

### Step 7: System Integration and Testing

Initialize the unified NewsBot 2.0 system and execute the comprehensive testing framework.

### Step 8: Evaluation and Documentation

Run the evaluation section to generate classification metrics, topic modeling assessments, summarization assessments, conversational performance results, and evaluation reports.

## 8. Verifying Successful Installation

After executing the notebook, verify that:

- All required libraries are imported successfully.
- The dataset is loaded correctly.
- All nine NLP components are available.
- The integrated NewsBot 2.0 system is initialized.
- Article analysis operations execute successfully.
- The conversational interface responds to queries.
- System testing completes successfully.
- Evaluation reports are generated.

### 8.1 Expected Reference Results

The completed project produced the following results:

| Verification Metric | Reference Result |
|---|---:|
| Available system components | 9/9 |
| Successful article analysis operations | 8/8 |
| Functional tests passed | 44/44 |
| Failed tests | 0 |
| Test errors | 0 |
| Reference articles | 1,440 |
| Classification accuracy | 95.83% |
| Macro F1-score | 95.43% |

These results represent the evaluated project configuration. Execution time and some model outputs may vary depending on hardware, library versions, model availability, and runtime conditions.

## 9. Basic Usage Examples

After successful initialization, users can interact with NewsBot 2.0 through natural language queries.

Example queries include:

- Show me technology news.
- Find positive technology articles.
- Find negative political news.
- Summarize an article.
- Compare business and technology news.
- Find related news articles.
- Analyze the sentiment of an article.

The system interprets supported user requests and generates responses using the appropriate NLP components.

## 10. Saving Evaluation Results

The evaluation framework generates structured reports for documenting system performance.

Evaluation outputs include:

- Classification performance metrics.
- Classification confusion matrix.
- Confidence calibration results.
- Topic modeling assessments.
- Summarization quality assessments.
- Conversational interface evaluation.
- System strengths and limitations.
- Recommendations for future improvements.

Evaluation files are saved under:

`data/results/evaluation/`

Download or copy important output files to persistent storage before disconnecting the Google Colab runtime.

## 11. Troubleshooting Guide

| Problem | Recommended Solution |
|---|---|
| ModuleNotFoundError | Run the notebook's dependency installation cells again. |
| Dataset file not found | Upload the required dataset and verify its configured path. |
| Missing NLP resources | Rerun the resource download and initialization cells. |
| Model download failure | Check the internet connection and retry initialization. |
| GPU unavailable | Use a CPU runtime if supported or reconnect when a GPU becomes available. |
| Out-of-memory error | Restart the runtime, reduce batch size, or use smaller processing workloads. |
| NameError | Execute all prerequisite notebook cells in sequential order. |
| Translation service failure | Check connectivity and retry the request later. |
| Slow execution | Enable GPU acceleration when available and reuse initialized models. |
| Missing evaluation files | Rerun the evaluation section and verify the output directory. |
| Runtime disconnected | Reconnect, restore required files, and rerun initialization cells. |

## 12. Security and Best Practices

- Never upload API keys, passwords, or authentication credentials to GitHub.
- Keep Kaggle credentials private.
- Use trusted sources when downloading datasets and pretrained models.
- Save important notebooks and evaluation results regularly.
- Preserve the original midterm implementation.
- Document dependency changes and system modifications.
- Verify generated summaries and analytical conclusions before relying on them.
- Review dataset licensing and redistribution requirements before publishing dataset files.

## 13. Installation Limitations

NewsBot 2.0 was developed and evaluated primarily in Google Colab.

The following limitations should be considered:

- Google Colab runtime sessions are temporary.
- GPU availability depends on resource allocation.
- Initial model downloads require internet access.
- External translation services may experience network or availability issues.
- Different library versions may affect reproducibility.
- Local installation and production deployment have not been independently validated.

The recommended installation method remains Google Colab using the setup instructions included in the project notebook.

## 14. Additional Documentation

For more information about NewsBot 2.0, refer to the accompanying project documentation:

- TECHNICAL_DOCUMENTATION.md — System architecture and implementation.
- API_REFERENCE.md — System classes, methods, parameters, and return values.
- USER_GUIDE.md — Instructions for using the system.
- TUTORIALS.md — Practical usage examples.
- FAQ.md — Frequently asked questions.
- BUSINESS_DOCUMENTATION.md — Business applications and potential value.
- EVALUATION_REPORT.md — System testing and performance evaluation.

## 15. Conclusion

NewsBot 2.0 provides an accessible environment for exploring advanced natural language processing techniques through Google Colab.

By following this installation guide, users can prepare the required environment, load the dataset, initialize the NLP components, execute the integrated system, and reproduce the project evaluation workflow.

The installation process supports academic learning, technical demonstrations, and future development of the NewsBot Intelligence System.
