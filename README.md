# Data Mining Project

![RUET Logo](RUET_logo.jpeg)

A comprehensive data mining project implementing fundamental techniques across six laboratory sessions for CSE 4120 - Data Mining course.

## 📋 Overview

This project demonstrates the complete data mining pipeline through systematic implementation of core algorithms and techniques. The analysis covers dataset exploration, preprocessing, classification, clustering, and association rule mining using real-world datasets.

## 📊 Datasets

- **Sleep Health Dataset**: Healthcare analytics for sleep disorder prediction (374 records)
- **Coffee Shop Transactions**: Market basket analysis for retail insights (1,000 transactions)

## 🔬 Laboratory Sessions

| Lab       | Focus                     | Techniques                                   | Key Results                               |
| --------- | ------------------------- | -------------------------------------------- | ----------------------------------------- |
| **Lab 1** | Dataset Analysis          | Statistical profiling, data exploration      | Comprehensive data structure analysis     |
| **Lab 2** | Exploratory Data Analysis | Visualization, correlation analysis          | 25+ professional visualizations           |
| **Lab 3** | Data Preprocessing        | Outlier detection (IQR), similarity measures | Clean datasets with similarity matrices   |
| **Lab 4** | Classification            | Decision Trees (Entropy, Gini)               | **92-93% accuracy** achieved              |
| **Lab 5** | Clustering                | K-means, Hierarchical clustering             | Optimal clusters with silhouette analysis |
| **Lab 6** | Association Rules         | FP-Growth algorithm                          | **173 frequent itemsets**, 15 rules       |

## 🛠 Technologies

**Languages**: Python, LaTeX  
**Libraries**: pandas, numpy, matplotlib, seaborn, scikit-learn, mlxtend  
**Tools**: Jupyter Notebook, VS Code

## 📁 Project Structure

```
DataMiningProject/
├── README.md                              # Project documentation
├── requirements.txt                       # Python dependencies
├── .gitignore                            # Git ignore rules
├── report.tex                            # LaTeX source
├── report.pdf                            # Generated report
├── sleepDisorderPrediction.ipynb         # Main analysis notebook
├── Sleep_health_and_lifestyle_dataset.csv
├── coffee_shop_transactions.csv
├── RUET_logo.jpeg
└── assets/                               # 25+ visualizations
    ├── correlation_heatmap.png
    ├── decision_tree_entropy.png
    ├── confusion_matrix.png
    └── ...
```

## 🚀 Quick Start

```bash
# Clone repository
git clone <repository-url>
cd DataMiningProject

# Setup environment
python -m venv dm_env
source dm_env/bin/activate  # Windows: dm_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run analysis
jupyter notebook sleepDisorderPrediction.ipynb

# Generate report (optional)
pdflatex report.tex
```

## 📈 Key Results

### Performance Metrics

- **Classification Accuracy**: 92-93% (Decision Trees)
- **Association Rules**: 15 high-quality rules (lift > 1.8)
- **Processing Time**: Sub-second execution for all algorithms
- **Visualizations**: professional charts and graphs

### Business Insights

- **Healthcare**: Sleep disorder prediction with 92% accuracy
- **Retail**: Cross-selling opportunities 


## 🔍 Key Findings

**Sleep Disorder Prediction**: Lifestyle and demographic factors strongly correlate with sleep health, enabling early intervention strategies.

**Retail Analytics**: Strong food-beverage associations discovered, providing specific product bundling recommendations with quantified impact.

**Market Basket Analysis**: 173 frequent itemsets identified, leading to 15 actionable association rules for inventory and promotional optimization.

## 🏫 Academic Information

**Institution**: Rajshahi University of Engineering & Technology (RUET)  
**Department**: Computer Science and Engineering  
**Course**: CSE 4120 - Data Mining  
**Level**: 4th Year, 1st Semester  


