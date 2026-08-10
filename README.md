\# Explainable Multi-Class DDoS Intrusion Detection System



\## Project Overview



This project presents an explainable multi-class machine learning-based Intrusion Detection System (IDS) for detecting and classifying Distributed Denial-of-Service (DDoS) and other network traffic categories using flow-based network traffic data.



The project investigates four supervised machine learning algorithms:



\* Decision Tree (DT)

\* Random Forest (RF)

\* Logistic Regression (LR)

\* Extreme Gradient Boosting (XGBoost)



The models are evaluated using standard classification metrics, and the best-performing model is further analysed using SHapley Additive exPlanations (SHAP) to improve the interpretability of the machine learning predictions.



The project was developed as part of an MEng Cyber Security dissertation.



\---



\## Research Motivation



DDoS attacks remain a significant threat to the availability of network services. Traditional signature-based intrusion detection methods are effective against known attack patterns but can have difficulties identifying new or evolving attacks.



Machine learning provides an alternative approach by learning patterns from network traffic data. However, many high-performing machine learning models can behave as black-box systems, making it difficult for cybersecurity analysts to understand why a particular prediction was made.



This project therefore combines:



\*\*Flow-based network traffic + Machine Learning + Multi-class Classification + Explainable AI\*\*



to investigate whether accurate intrusion detection can be combined with interpretable model predictions.



\---



\## Project Objectives



The main objectives of the project are:



1\. To investigate existing research on machine learning-based intrusion detection and DDoS attack detection through a literature review.

2\. To design a multi-class intrusion detection system capable of detecting and classifying benign and DDoS-related network traffic using flow-based network traffic data.

3\. To apply and compare Decision Tree, Random Forest, Logistic Regression and XGBoost for multi-class intrusion detection.

4\. To evaluate the models using accuracy, precision, recall, F1-score, confusion matrices and classification reports.

5\. To identify the machine learning algorithm that achieves the highest classification performance under the experimental conditions.

6\. To apply SHAP to the selected model to analyse feature contributions and improve model transparency.

7\. To develop a prediction framework capable of classifying previously unseen network traffic samples.



\---



\## System Methodology



The overall workflow of the project is:



```text

Flow-Based Network Traffic Dataset

&#x20;               |

&#x20;               v

&#x20;       Data Preprocessing

&#x20;  Cleaning / Encoding / Scaling

&#x20;               |

&#x20;               v

&#x20;      Feature Preparation

&#x20;               |

&#x20;               v

&#x20;     Machine Learning Models

&#x20;  +--------+--------+--------+---------+

&#x20;  |   DT   |   RF   |   LR   | XGBoost |

&#x20;  +--------+--------+--------+---------+

&#x20;               |

&#x20;               v

&#x20;      Performance Evaluation

&#x20;Accuracy / Precision / Recall /

&#x20;F1-Score / Confusion Matrix

&#x20;               |

&#x20;               v

&#x20;       Model Comparison

&#x20;               |

&#x20;               v

&#x20;       Best Model Selection

&#x20;            XGBoost

&#x20;               |

&#x20;               v

&#x20;       SHAP Explainability

&#x20;      Global \& Local Analysis

&#x20;               |

&#x20;               v

&#x20;      Prediction Framework

&#x20;     Unseen Traffic Classification

```



\---



\## Machine Learning Models



\### Decision Tree



Decision Tree is a supervised classification algorithm that uses a hierarchical structure of decision rules to classify network traffic.



\*\*Advantages:\*\*



\* Easy to understand

\* Relatively fast

\* Provides interpretable decision rules

\* Suitable as a baseline classifier



\*\*Limitation:\*\*



\* Can overfit complex datasets



\### Random Forest



Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve robustness and classification performance.



\*\*Advantages:\*\*



\* Robust against overfitting

\* Good classification performance

\* Handles complex feature relationships

\* Suitable for large datasets



\### Logistic Regression



Logistic Regression was used as a baseline statistical classification model.



\*\*Advantages:\*\*



\* Simple implementation

\* Computationally efficient

\* Relatively interpretable

\* Useful for comparison with non-linear models



\### XGBoost



Extreme Gradient Boosting (XGBoost) is an ensemble learning algorithm based on gradient boosting.



It was selected because of its ability to model complex non-linear relationships and provide strong predictive performance on structured datasets.



\---



\## Model Evaluation



The classifiers were evaluated using the same testing data and evaluation strategy.



The following metrics were used:



| Metric                | Purpose                                                               |

| --------------------- | --------------------------------------------------------------------- |

| Accuracy              | Measures the overall proportion of correctly classified samples       |

| Precision             | Measures how many predicted instances of a class were correct         |

| Recall                | Measures how many actual instances of a class were correctly detected |

| F1-score              | Provides a balance between precision and recall                       |

| Confusion Matrix      | Shows correct and incorrect predictions for each class                |

| Classification Report | Provides class-level precision, recall, F1-score and support          |



Using multiple metrics provides a more comprehensive evaluation than relying on accuracy alone.



\---



\## Experimental Results



The four machine learning models were compared under the same experimental conditions.



The best overall performance was achieved by \*\*XGBoost\*\*.



\### XGBoost Performance



| Metric    |     Result |

| --------- | ---------: |

| Accuracy  | \*\*94.13%\*\* |

| Precision | \*\*94.06%\*\* |

| Recall    | \*\*94.13%\*\* |

| F1-score  | \*\*93.77%\*\* |



These results indicate that XGBoost provided the strongest overall classification performance among the evaluated models under the experimental conditions used in this project.



The detailed model comparison results are available in:



```text

results/tables/model\_comparison\_results.csv

results/tables/model\_performance.csv

```



\---



\## Explainable AI with SHAP



After comparing the four machine learning models, SHapley Additive exPlanations (SHAP) was applied to the selected XGBoost model.



SHAP was used to investigate how individual flow-based network traffic features contributed to model predictions.



Two forms of explanation were considered:



\### Global Explanation



Global SHAP analysis identifies the features that have the greatest overall influence on the model's predictions.



This helps identify important characteristics of network traffic used by the model during classification.



\### Local Explanation



Local SHAP analysis explains the contribution of individual features for specific network traffic predictions.



This provides additional insight into why a particular flow was classified as a particular traffic category.



SHAP visualisations are available in:



```text

notebook/shap\_feature\_importance.png

notebook/shap\_summary\_plot.png

results/figures/Figure5\_1\_SHAP\_Summary.png

results/figures/Figure\_4\_6\_SHAP\_Feature\_Importance.png

```



The top SHAP feature results are also available in:



```text

results/tables/top20\_shap\_features.csv

```



\---



\## Prediction Framework



A prediction framework was developed to demonstrate how the trained model can be used to classify previously unseen network traffic.



The prediction process follows the same preprocessing approach used during model development:



```text

New Network Flow

&#x20;      |

&#x20;      v

Feature Validation

&#x20;      |

&#x20;      v

Preprocessing

&#x20;      |

&#x20;      v

Feature Scaling

(if required)

&#x20;      |

&#x20;      v

Trained XGBoost Model

&#x20;      |

&#x20;      v

Predicted Traffic Class

```



This approach helps maintain consistency between the training and prediction stages.



The prediction demonstration is available in:



```text

notebook/10\_Prediction\_Demo.ipynb

```



\---



\## Project Structure



```text

Explainable-Multi-Class-DDoS-IDS/

│

├── .gitignore

│

├── 02\_Random\_Forest\_Model.ipynb

│

├── notebook/

│   ├── 01\_Dataset\_Understanding.ipynb

│   ├── 02\_Random\_Forest\_Model.ipynb

│   ├── 03\_Decision\_Tree\_Model.ipynb

│   ├── 04\_Logistic\_Regression\_Model.ipynb

│   ├── 05\_XGBoost\_Model.ipynb

│   ├── 06\_XAI\_SHAP.ipynb

│   ├── 07\_Create\_Results\_Tables.ipynb

│   ├── 08\_Model\_Comparison.ipynb

│   ├── 09\_Save\_Model.ipynb

│   ├── 10\_Prediction\_Demo.ipynb

│   ├── shap\_feature\_importance.png

│   └── shap\_summary\_plot.png

│

└── results/

&#x20;   ├── figures/

&#x20;   │   ├── Figure4\_1\_RF\_CM.png

&#x20;   │   ├── Figure4\_2\_DT\_CM.png

&#x20;   │   ├── Figure4\_3\_LR\_CM.png

&#x20;   │   ├── Figure4\_4\_XGB\_CM.png

&#x20;   │   ├── Figure5\_1\_SHAP\_Summary.png

&#x20;   │   ├── Figure\_4\_6\_SHAP\_Feature\_Importance.png

&#x20;   │   └── f1\_score\_comparison.png

&#x20;   │

&#x20;   └── tables/

&#x20;       ├── model\_comparison\_results.csv

&#x20;       ├── model\_performance.csv

&#x20;       └── top20\_shap\_features.csv

```



\---



\## Technologies Used



\### Programming Language



\* Python



\### Core Libraries



\* Pandas

\* NumPy

\* Scikit-learn

\* XGBoost

\* SHAP

\* Matplotlib

\* SciPy

\* Joblib



\### Development Environment



\* Jupyter Notebook

\* Python virtual environment

\* Git

\* GitHub



\---



\## Dataset



The project uses a publicly available flow-based network traffic dataset containing benign and malicious network traffic.



The dataset contains statistical characteristics of network flows rather than packet payload contents.



Examples of flow-based features include:



\* Flow duration

\* Total forward packets

\* Total backward packets

\* Packet lengths

\* Flow bytes per second

\* Flow packets per second

\* Inter-arrival time statistics

\* Header-related features

\* Packet transmission statistics



The original dataset is \*\*not included in this GitHub repository\*\* because of its size and dataset distribution considerations.



The `data/` directory is excluded using `.gitignore`.



\---



\## Running the Project



\### 1. Clone the repository



```bash

git clone https://github.com/Jacktillo/Explainable-Multi-Class-DDoS-IDS.git

```



\### 2. Enter the project directory



```bash

cd Explainable-Multi-Class-DDoS-IDS

```



\### 3. Create a Python virtual environment



```bash

python -m venv .venv

```



\### 4. Activate the environment on Windows



```bash

.venv\\Scripts\\activate

```



\### 5. Install the required libraries



```bash

pip install pandas numpy matplotlib scipy scikit-learn xgboost shap joblib

```



\### 6. Add the required dataset



Place the required dataset in the appropriate local `data/` directory.



The dataset is intentionally excluded from GitHub.



\### 7. Run the notebooks



The notebooks should be executed in the following general order:



```text

01\_Dataset\_Understanding.ipynb

&#x20;       ↓

02\_Random\_Forest\_Model.ipynb

03\_Decision\_Tree\_Model.ipynb

04\_Logistic\_Regression\_Model.ipynb

05\_XGBoost\_Model.ipynb

&#x20;       ↓

06\_XAI\_SHAP.ipynb

&#x20;       ↓

07\_Create\_Results\_Tables.ipynb

08\_Model\_Comparison.ipynb

&#x20;       ↓

09\_Save\_Model.ipynb

&#x20;       ↓

10\_Prediction\_Demo.ipynb

```



\---



\## Limitations



The project has several limitations.



\* The experiments depend on the characteristics and distributions of the selected dataset.

\* The dataset is not representative of every possible real-world network environment.

\* Machine learning performance may change when applied to traffic from a different network environment.

\* The prediction framework demonstrates classification of unseen samples but does not represent a complete production network monitoring system.

\* Explainability results are dependent on the selected machine learning model and the characteristics of the input data.



\---



\## Future Work



Possible future improvements include:



\* Testing additional network traffic datasets.

\* Evaluating additional machine learning and deep learning models.

\* Investigating real-time network traffic detection.

\* Improving handling of class imbalance.

\* Performing additional feature selection and optimisation.

\* Evaluating the system against traffic from different network environments.

\* Integrating the IDS with a live network monitoring environment.

\* Expanding the explainability analysis to additional models and attack categories.



\---



\## Academic Context



This project was developed as part of an \*\*MEng Cyber Security dissertation\*\*.



\### Dissertation Title



\*\*An Explainable Multi-Class Machine Learning-Based Intrusion Detection System for DDoS Attack Detection Using Flow-Based Network Traffic Data\*\*



\---



\## Disclaimer



This repository is intended for academic and research purposes. The results represent the experimental conditions and dataset used during the dissertation project and should not be interpreted as a production-ready intrusion prevention system.



