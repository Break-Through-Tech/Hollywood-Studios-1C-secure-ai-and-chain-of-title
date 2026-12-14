
# CRG DP: Development + Packaging Intelligence for Hollywood Studios

**Break Through Tech AI Studio | Fall 2026**  
**Host Company:** Hollywood Studios  
**Team:** Hollywood Studios 1C

CRG DP (Development + Packaging) is an extension of the existing Hollywood Studios CRG platform that introduces screenplay analysis and data-driven film packaging capabilities. The project combines machine learning, screenplay extraction, and AI-powered analysis to help users make more informed decisions throughout the film development and packaging process.

---

## 👥 Team Members

All four team members contributed collaboratively and shared responsibilities throughout the project. Our work included application development, coding, Google Colab notebooks, dataset creation and preparation, exploratory data analysis, model development, research, presentation design, and documentation.

| Name | GitHub Handle | Contributions |
|---|---|---|
| Betul Gurkan | [@betul0](https://github.com/betul0) | Data exploration, visualization, overall project coordination, and collaborative contributions across application development, coding, datasets, and presentation development. |
| Sreya Gudipati | [@SSriya17](https://github.com/SSriya17) | Data collection, exploratory data analysis (EDA), dataset documentation, application development and coding, and project coordination. Also helped lead the project, organize team progress, and bring the different technical components together. |
| Srijana Shrestha | [@Sriyana-gits](https://github.com/Sriyana-gits) | Data preprocessing, feature engineering, data validation, and collaborative contributions across application development, Google Colab, datasets, and presentation development. |
| Zaer Bin Zaqy | [@zayeihr](https://github.com/zayeihr) | Model selection, hyperparameter tuning, model training and optimization, and collaborative contributions across application development, datasets, analysis, and presentation development. |

Although we had individual areas of focus, responsibilities were shared throughout the project. Everyone contributed to the coding, application development, dataset preparation, Google Colab work, research, analysis, and final presentation. Sreya also took on additional project-lead responsibilities while remaining actively involved in the technical implementation.

---

## 🎯 Project Highlights

- Extended the existing CRG platform by introducing two major capabilities: a Development engine for screenplay analysis and a Packaging engine for film performance predictions.
- Built a film dataset containing 23,724 IMDb feature films from 2010–2025, including 241 films with verified budget and worldwide gross information for box-office modeling.
- Identified and addressed significant data-quality issues by detecting 2,000 fake placeholder records among 2,993 TMDB records.
- Developed and evaluated machine learning models, achieving a 0.76 ROC-AUC for predicting whether worldwide gross exceeds budget and an R² of 0.51 for worldwide gross prediction.
- Implemented screenplay analysis capabilities that extract characters, scenes, dialogue, and other screenplay information while supporting grounded question answering.
- Incorporated data-grounding guardrails to prevent the system from generating unsupported information.

---

## 📖 Project Overview

### Objective

CRG DP (Development + Packaging) expands the existing Hollywood Studios CRG platform by introducing two additional components:

1. **Development Engine:** Provides screenplay analysis, script extraction, and AI-powered question answering grounded in screenplay content.
2. **Packaging Engine:** Uses machine learning models to estimate box-office performance, audience reception, and potential financial outcomes.

The objective is to create a more comprehensive platform that helps users analyze screenplays and evaluate potential film packages using historical film data and predictive modeling.

### Motivation

Film development and packaging involve several decisions that require evaluating screenplay content, potential audience reception, comparable films, budgets, and projected box-office performance.

These decisions often require reviewing multiple sources of information and considering different scenarios.

CRG DP aims to simplify this process by bringing screenplay analysis and predictive modeling into one platform.

### Business Relevance to Hollywood Studios

The project supports Hollywood Studios by expanding the existing CRG workflow with additional analytical capabilities.

The Development engine allows users to ask questions about screenplay content, including characters, dialogue, scenes, and locations.

The Packaging engine helps users explore potential film outcomes using historical data, including estimated worldwide gross, recoupment probabilities, comparable films, and expected IMDb ratings.

Users can also modify different project assumptions, such as budget, genre, release month, studio, and franchise status, to explore how these changes affect model predictions.

By combining these capabilities, CRG DP provides additional data-driven insights that can support film development and packaging decisions.

---

## ⚙️ System Capabilities

### 1. Development Engine

The Development engine focuses on extracting information from screenplays and allowing users to interact with that information through grounded questions and AI-assisted analysis.

Its main capabilities include:

- **Screenplay Extraction:** Identifies screenplay elements such as characters, scenes, dialogue, locations, and keywords.
- **Script Facts:** Retrieves factual information directly from extracted screenplay content.
- **LLM Judgement Mode:** Allows more advanced screenplay analysis while referencing relevant scene numbers.
- **Strict No-LLM Mode:** Provides factual responses and refuses questions that require unsupported subjective opinions.

#### Development Engine Testing

The team tested screenplay extraction using *Five Feet and Rising* by Peter Sollett.

The extraction produced the following results:

| Screenplay Detail | Result |
|---|---:|
| Pages | 37 |
| Scenes | 27 |
| Characters | 12 |
| Most frequent speaker | Victor |
| Victor's dialogue | 80 lines |
| Scenes featuring Victor | 19 |

The system successfully identified Victor as the most frequent speaker, demonstrating how screenplay information can be extracted and retrieved through the Development engine.

### 2. Packaging Engine

The Packaging engine uses trained machine learning models to estimate potential film performance.

Its main capabilities include:

- **Worldwide Gross Prediction:** Estimates potential worldwide box-office revenue.
- **Recoupment Odds:** Estimates the probability that a film's worldwide gross exceeds its budget.
- **What-If Analysis:** Allows users to modify budget, genre, release month, studio, and franchise status to explore different scenarios.
- **Comparable Films:** Identifies historical films that can be used as comparisons.
- **IMDb Rating Prediction:** Estimates expected audience reception through predicted IMDb ratings.

The goal is to provide users with additional insights into potential film performance based on historical data rather than relying exclusively on assumptions.

---

## 📊 Data Exploration and Dataset Preparation

### Data Sources

The project primarily utilized IMDb and TMDB data to develop the film dataset and support the machine learning workflows.

| Dataset | Size | Purpose |
|---|---:|---|
| IMDb Feature Films | 23,724 films (2010–2025) | Film information and IMDb rating modeling |
| Verified Budget and Worldwide Gross Subset | 241 films | Box-office prediction |
| TMDB Records Audited | 2,993 records | Data validation and cleaning |
| Fake TMDB Placeholder Records | 2,000 records identified | Excluded from modeling and evaluation |

The team used Google Colab notebooks to support dataset preparation, exploration, preprocessing, and model development.

### Data Cleaning and Preprocessing

An important part of the project involved identifying inconsistencies in the collected film data.

During the TMDB data audit, the team discovered that a substantial number of records were fake placeholders rather than valid film entries.

The audit identified 2,000 fake placeholder records out of 2,993 reviewed records.

The team also reported removing affected rows from the modeling table and saved test predictions before evaluation.

| Data Cleaning Result | Rows Removed | Percentage |
|---|---:|---:|
| Modeling Table | 1,210 / 1,451 | 83% |
| Saved Test Predictions | 92 / 122 | 75% |

This preprocessing step was important because invalid records could negatively affect model training and produce misleading evaluation results.

The team prioritized data validation and cleaning to improve the reliability of the datasets used for model development.

---

## 📈 Exploratory Data Analysis and Visualizations

### Visualization 1: TMDB Data Quality Audit

The following summary illustrates the placeholder-record issue discovered during data validation.

| Category | Records |
|---|---:|
| Total TMDB records reviewed | 2,993 |
| Fake placeholder records identified | 2,000 |
| Remaining records after removing identified placeholders | 993 |

**Key Insight:**

Approximately 67% of the audited TMDB records were identified as fake placeholders.

This highlighted the importance of validating the source data before using it for model development. Removing invalid records helped prevent unreliable data from influencing model evaluation.

### Visualization 2: Machine Learning Model Performance

The following visualization summarizes the reported model evaluation results.

| Model / Prediction Task | Metric | Result |
|---|---|---:|
| Logistic Regression: Gross Exceeds Budget | ROC-AUC | 0.76 |
| Ridge Regression: Worldwide Gross | R² | 0.51 |
| Budget-Only Baseline | R² | 0.45 |
| Gradient Boosting: IMDb Rating | R² | 0.36 |
| Audience Reach / Votes | R² | 0.18 |

**Key Insight:**

The worldwide gross Ridge regression model achieved an R² of 0.51, outperforming the budget-only baseline of 0.45.

The gross-over-budget classification model achieved a ROC-AUC of 0.76, demonstrating predictive performance above the 0.50 coin-flip reference.

These findings demonstrate the importance of comparing models against simpler baselines rather than evaluating performance in isolation.

---

## 🧠 Model Development and Technical Approach

### Model Selection

The Packaging engine uses different machine learning approaches depending on the prediction task.

| Model | Prediction Task | Evaluation Metric |
|---|---|---|
| Logistic Regression | Predicting whether worldwide gross exceeds budget | ROC-AUC |
| Ridge Regression | Predicting worldwide gross | R² |
| Gradient Boosting | Predicting IMDb ratings | R² |

These models were selected and evaluated based on their respective prediction tasks.

### Technical Approach

The overall modeling workflow involved:

1. Collecting and preparing IMDb and TMDB film datasets.
2. Exploring the datasets using Google Colab.
3. Identifying invalid records and addressing data-quality issues.
4. Preparing the available film features for model development.
5. Training different models for classification and regression tasks.
6. Evaluating model performance using appropriate metrics.
7. Comparing predictions against baseline results.
8. Integrating model outputs into the Packaging workflow.

### Packaging Model Evaluation

The team evaluated the models using the reported cross-validation results.

| Prediction Task | Model | Result |
|---|---|---:|
| Gross exceeds budget | Logistic Regression | ROC-AUC: 0.76 |
| Worldwide gross | Ridge Regression | R²: 0.51 |
| IMDb rating | Gradient Boosting | R²: 0.36 |
| Audience reach / votes | Model evaluation | R²: 0.18 |

An earlier XGBoost experiment demonstrated overfitting, with a training R² of 0.997 and a test R² of -0.07.

This highlighted the importance of evaluating generalization rather than relying only on training performance.

---

## 💻 Code Highlights and Project Components

The project involved collaborative development across the application, Google Colab notebooks, datasets, and machine learning components.

The main areas of implementation include:

| Component | Description |
|---|---|
| Google Colab Notebook | Contains the team's Google Colab link and provides access to the dataset exploration, preprocessing, data validation, exploratory data analysis, and model development workflow. |
| IMDb Dataset Processing | Supports collection and preparation of film information for analysis and modeling. |
| TMDB Data Cleaning | Identifies placeholder records and removes invalid data before model evaluation. |
| Classification Model | Predicts whether a film's worldwide gross exceeds its budget. |
| Worldwide Gross Regression | Estimates potential worldwide box-office revenue. |
| IMDb Rating Prediction | Estimates expected audience ratings. |
| Development Engine | Extracts screenplay information and supports grounded question answering. |
| Packaging Engine | Integrates model predictions, comparable films, and what-if analysis. |
| Application Interface | Connects the Development and Packaging capabilities into the CRG platform. |

### Repository Structure

The repository contains the following main components:

```text
Hollywood-Studios-1C-secure-ai-and-chain-of-title/
│
├── data/
│   └── Film datasets and related project data
│
├── notebooks/
│   └── Google Colab notebooks for data exploration,
│       preprocessing, and model development
│
├── .gitignore
│
├── Challenge-Project-Overview.md
│
├── Getting-Started-for-Fellows.md
│
├── README.md
│
└── requirements.txt
```

The application and modeling workflows are developed collaboratively using the project repository and shared development materials.

---

## 📉 Results and Key Findings

### Packaging Results

The reported model evaluation results demonstrate the following:

- The Logistic Regression classifier achieved a ROC-AUC of 0.76 when predicting whether worldwide gross exceeds budget.
- The Ridge Regression model achieved an R² of 0.51 for worldwide gross prediction.
- The worldwide gross model outperformed the budget-only baseline, which achieved an R² of 0.45.
- The Gradient Boosting model achieved an R² of 0.36 for IMDb rating prediction.
- Audience reach / votes achieved a reported R² of 0.18.

### Development Results

The Development engine successfully extracted screenplay information from *Five Feet and Rising*.

The system identified 27 scenes, 12 characters, and 80 dialogue lines for the most frequent speaker, Victor.

The project also demonstrated factual question answering and scene-referenced analysis.

### Overall Findings

The project demonstrated that combining structured film data, machine learning, and screenplay-grounded AI capabilities can provide additional analytical support for film development and packaging.

One of the most important findings was that data quality directly affects model reliability. Identifying and removing placeholder records was an important step before evaluating predictive performance.

---

## 💭 Discussion and Reflection

### What Worked Well

- The integration of Development and Packaging created a more comprehensive workflow for screenplay analysis and film evaluation.
- The screenplay extraction workflow successfully identified characters, scenes, dialogue, and other script information.
- The TMDB audit helped identify a significant data-quality issue before model evaluation.
- The machine learning models produced measurable results that could be compared against baseline performance.
- The team collaborated across application development, dataset preparation, Google Colab, model development, and presentation design.
- The project demonstrated how AI and machine learning can support practical decision-making in the entertainment industry.

### Challenges and What We Learned

One of the major challenges was working with inconsistent and unreliable film records. The discovery of fake TMDB placeholder records required additional data validation and cleaning before model evaluation.

Another challenge involved model overfitting. The earlier XGBoost experiment achieved a very high training R² but performed poorly on test data. This reinforced the importance of evaluating models on data they have not seen before.

The relatively small subset of 241 films with verified budget and worldwide gross information also limited the amount of data available for box-office modeling.

Throughout the project, we learned that building a useful AI application requires more than just training a model. Data quality, model evaluation, application integration, and clear communication of limitations are equally important.

### Team Reflection

Working collaboratively across the different parts of the project allowed us to understand how the individual components fit together into a complete application.

Each team member contributed to the technical implementation, data preparation, research, analysis, and presentation. This collaboration helped us make decisions, troubleshoot challenges, and improve the final project.

---

## 🚀 Setup and Installation

### Prerequisites

- Python
- Git
- Google Colab (for notebook-based analysis)
- Access to the project repository and required datasets

### 1. Clone the Repository

```bash
git clone https://github.com/Break-Through-Tech/Hollywood-Studios-1C-secure-ai-and-chain-of-title.git
```

Navigate into the repository:

```bash
cd Hollywood-Studios-1C-secure-ai-and-chain-of-title
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**macOS / Linux:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

Install the packages listed in the provided requirements file:

```bash
pip install -r requirements.txt
```

### 4. Access the Notebooks

Navigate to the `notebooks/` directory and open the relevant Google Colab notebook.

The notebooks support the project's dataset exploration, preprocessing, and model development workflows.

Make sure the required datasets are available in the locations referenced by the notebook before executing its cells.

### 5. Access the Project Data

The `data/` directory contains the project's data resources.

The project uses IMDb and TMDB film information. Any additional data access requirements should follow the instructions in the notebook and the applicable source terms.

### 6. Application Access

The Development and Packaging capabilities are part of the team's CRG DP application.

Use the application demo or deployment link shared by the project team to access the interactive workflows.

The application provides access to screenplay analysis, packaging predictions, and related project capabilities.

---

## ⚠️ Limitations and Guardrails

The project is limited by the availability of information in its datasets.

The following information is not currently supported by the available data:

| Unsupported Information | Reason |
|---|---|
| Cast and Directors | Actor and director names are not included in the available data. |
| Territory Gross | Country-level box-office splits are not included. |
| Streaming Deals | Licensing and SVOD deal values are not included. |
| Marketing Spend | P&A campaign budget information is not included. |

The system is designed to avoid generating unsupported answers when the necessary information is unavailable.

Additionally, model predictions represent estimates based on historical data and should not be treated as guaranteed financial outcomes.

---

## 🔮 Next Steps and Future Improvements

The team identified several opportunities to expand the project's capabilities:

1. **IMDb Cast and Crew Integration:** Incorporate cast and crew information to support actor and director packaging analysis.
2. **Expanded Development Analysis:** Enable LLM mode for scene-cited Development notes to support more advanced screenplay analysis.
3. **Expanded TMDB Dataset:** Retrieve TMDB information for the remaining approximately 22,700 films beyond the currently verified subset.
4. **Improved Model Performance:** Continue evaluating different modeling approaches and improving generalization.
5. **Expanded Dataset Coverage:** Increase the number of films with verified budget and worldwide gross information.
6. **Additional Testing:** Test screenplay extraction and question answering across a broader range of screenplays.

These improvements would help make CRG DP more comprehensive and useful for film development and packaging workflows.

---

## 📄 License

This project was developed as part of the Break Through Tech AI Studio Challenge Project in collaboration with Hollywood Studios.

The project does not currently specify an open-source license. Use and redistribution of the code and associated materials should follow the requirements and permissions established by the project stakeholders.

---

## 🙌 References and Acknowledgements

### Data Sources

- [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/)
- [The Movie Database (TMDB) Developer Documentation](https://developer.themoviedb.org/docs)

### Project Resources

- Break Through Tech AI Studio
- Hollywood Studios
- Hollywood Studios 1C Challenge Project

### Acknowledgements

We would like to thank Hollywood Studios, Break Through Tech AI Studio, our Challenge Advisor, and program staff for their guidance, feedback, and support throughout the project.

We also appreciate the collaborative effort of all four team members in bringing CRG DP from the initial research and data exploration stages to the final application and presentation.
