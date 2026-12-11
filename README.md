**Name:** Sai Rohit Varma Kantem  
**Portfolio:** AI for Business – Applied Machine Learning Projects

---

## Portfolio Overview

This portfolio presents seven projects completed throughout the AI for Business course. These projects demonstrate the practical application of artificial intelligence, machine learning, deep learning, and natural language processing to business and technology problems.

The portfolio covers data analysis, predictive modeling, classification, model optimization, dimensionality reduction, neural networks, and text classification using Python and Google Colab.

---

## Reflection

Throughout this course, I developed a practical understanding of artificial intelligence and machine learning through hands-on assignments. Each project helped me understand how different algorithms work, how to evaluate their performance, and how they can be applied to real-world business problems.

One of the most important lessons I learned is that accuracy alone does not always represent the effectiveness of a machine learning model. Metrics such as precision, recall, F1-score, confusion matrices, and ROC-AUC provide a more comprehensive understanding of model performance.

I also learned how feature scaling, hyperparameter tuning, cross-validation, and dimensionality reduction influence model accuracy and computational efficiency. For example, scaling the features significantly improved the performance of my Support Vector Machine model. Similarly, the dimensionality reduction project demonstrated that reducing the number of features does not necessarily improve every machine learning algorithm.

The artificial neural network and natural language processing projects helped me understand how deep learning can be used for image recognition and automated text classification.

Overall, this course strengthened my technical and analytical skills and helped me understand how AI can support business decision-making, improve operational efficiency, automate processes, and solve complex problems. I look forward to applying these skills to future business and technology projects.

---

## Technical Skills Developed

- Python programming
- Data preprocessing and feature scaling
- Exploratory data analysis and visualization
- Supervised machine learning
- Classification and regression
- Cross-validation and hyperparameter tuning
- Ensemble learning
- Dimensionality reduction
- Artificial neural networks and deep learning
- Natural language processing
- Model evaluation and performance optimization

### Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy
- TensorFlow
- Keras
- TensorBoard
- NLTK
- Hugging Face Datasets
- Graphviz
- GitHub

---

## Projects Completed in This Course

### Project 1 – Chapter 1: Machine Learning Review

**Objective**

Explore fundamental machine learning concepts through a California housing price prediction problem.

**Project Description**

This project focused on analyzing California housing data and understanding the relationship between median income, geographic location, and median house values. The assignment included data visualization, cluster center visualization, regression model evaluation, and hyperparameter optimization.

**Key Concepts and Techniques**

- California housing dataset
- Exploratory data analysis
- Geographic data visualization
- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- Root Mean Squared Error (RMSE)
- Cross-validation
- GridSearchCV
- RandomizedSearchCV

**Key Learning Outcome**

This project helped me understand how different regression models can be evaluated and optimized to improve prediction performance.

**Business Applications**

- Real estate price estimation
- Property investment analysis
- Market valuation
- Financial forecasting

[View Project 1 – Machine Learning Review](https://docs.google.com/document/d/1vgcW0bss8FoAsSPtmlEGqimA9qu6CXYZ/edit)

---

### Project 2 – Chapter 3: Classification

**Objective**

Develop and evaluate binary classification models using the MNIST handwritten digit dataset.

**Project Description**

This project explored how machine learning models classify handwritten digits. The assignment included binary classification for identifying the digit 5 and an additional classification task for identifying the digit 3.

The project emphasized the importance of evaluating classifiers using multiple performance metrics rather than relying only on accuracy.

**Key Concepts and Techniques**

- MNIST dataset
- Binary classification
- Stochastic Gradient Descent Classifier
- Random Forest Classifier
- Confusion matrix
- Precision and recall
- F1-score
- ROC curve and ROC-AUC

**Key Results – Digit 3 Classification**

| Evaluation Metric | Result |
| --- | ---: |
| Accuracy | 95.83% |
| Precision | 91.11% |
| Recall | 65.54% |
| F1-score | 76.24% |
| ROC-AUC | 95.99% |

**Key Learning Outcome**

Although the model achieved high accuracy, its lower recall demonstrated the importance of evaluating how effectively a classifier identifies positive cases.

**Business Applications**

- Fraud detection
- Automated document processing
- Customer classification
- Medical image classification

[Open Project 2 in Google Colab](https://colab.research.google.com/drive/1dXCVvJBXiSukWAaz8kbh0a2XrCq3Lg76)

---

### Project 3 – Chapter 5: Support Vector Machines

**Objective**

Train and optimize Support Vector Machine classifiers to identify wine cultivators based on chemical characteristics.

**Project Description**

This project used the Wine dataset, which contains 178 samples belonging to three different cultivator classes. Linear and kernel-based SVM models were evaluated to determine how feature scaling and hyperparameter optimization affect classification performance.

**Key Concepts and Techniques**

- Wine dataset
- LinearSVC
- Support Vector Classification
- One-vs-Rest classification
- StandardScaler
- Radial Basis Function kernel
- Cross-validation
- RandomizedSearchCV
- Hyperparameter tuning

**Key Results**

| Model or Evaluation | Accuracy |
| --- | ---: |
| Linear SVM without scaling – Cross-validation | 91.00% |
| Linear SVM with scaling – Cross-validation | 97.75% |
| Default RBF SVM – Cross-validation | 96.98% |
| Optimized SVM – Cross-validation | 99.26% |
| Optimized SVM – Test set | 97.78% |

**Key Learning Outcome**

Feature scaling significantly improved model convergence and classification performance. Hyperparameter tuning further improved the model's cross-validation accuracy.

**Business Applications**

- Product quality classification
- Customer churn prediction
- Email spam detection
- Pattern recognition

[Open Project 3 in Google Colab](https://colab.research.google.com/drive/1waFqOyhWvkwEjdTmL2Mp44LXFmDu4LGk)

---

### Project 4 – Chapter 6: Decision Trees

**Objective**

Develop and optimize a Decision Tree classifier and compare its performance with an ensemble of Decision Trees.

**Project Description**

This project used a synthetic moons dataset containing 10,000 samples. Grid search and cross-validation were used to identify suitable hyperparameters for a Decision Tree classifier.

The assignment also involved training 1,000 Decision Trees on randomly selected subsets of the training data and combining their predictions through majority voting.

**Key Concepts and Techniques**

- Decision Tree Classification
- GridSearchCV
- Cross-validation
- Tree depth optimization
- Maximum leaf nodes
- ShuffleSplit
- Ensemble learning
- Majority voting
- Decision boundary visualization
- Overfitting and generalization

**Key Results**

| Model | Test Accuracy |
| --- | ---: |
| Optimized Decision Tree | 85.95% |
| Individual Trees – Average | 80.57% |
| Ensemble of 1,000 Trees | 87.30% |

**Key Learning Outcome**

Combining multiple Decision Trees improved overall prediction accuracy compared with the individual optimized Decision Tree. This demonstrated the benefits of ensemble learning and majority voting.

**Business Applications**

- Loan approval decisions
- Customer churn prediction
- Risk assessment
- Customer segmentation

[Open Project 4 in Google Colab](https://colab.research.google.com/drive/18bLAqYHbUIs1tcHZwen6l4gwA0a7FGmy)

---

### Project 5 – Chapter 8: Dimensionality Reduction

**Objective**

Investigate how dimensionality reduction affects machine learning performance, computational efficiency, and data visualization.

**Project Description**

This project used the MNIST dataset to compare machine learning models before and after applying Principal Component Analysis (PCA).

PCA reduced the original 784 input features to 154 principal components while retaining approximately 95% of the original variance.

The assignment also explored t-SNE and other dimensionality reduction techniques to visualize handwritten digit clusters in two dimensions.

**Key Concepts and Techniques**

- Principal Component Analysis (PCA)
- t-Distributed Stochastic Neighbor Embedding (t-SNE)
- Locally Linear Embedding (LLE)
- Multidimensional Scaling (MDS)
- Linear Discriminant Analysis (LDA)
- Random Forest Classification
- SGD Classification
- Explained variance
- High-dimensional data visualization

**Key Results**

| Model | Original Accuracy | Accuracy After PCA |
| --- | ---: | ---: |
| Random Forest | 97.05% | 94.88% |
| SGD Classifier | 87.40% | 89.59% |

| Model | Original Training Time | Training Time After PCA |
| --- | ---: | ---: |
| Random Forest | 61 seconds | 220 seconds |
| SGD Classifier | 230 seconds | 42.4 seconds |

**Key Learning Outcome**

Dimensionality reduction does not always improve every model. PCA improved both the accuracy and training speed of the SGD classifier, while the Random Forest classifier became slower and less accurate.

This demonstrated the importance of evaluating the trade-offs between computational efficiency and predictive performance.

**Business Applications**

- High-dimensional customer data analysis
- Data compression
- Customer segmentation
- Financial data analysis
- Large-scale data visualization

[Open Project 5 in Google Colab](https://colab.research.google.com/drive/1vRPxGLWEgYk0Nt3VbPaEMne43r2Fn0o_)

---

### Project 6 – Chapter 10: Artificial Neural Networks

**Objective**

Develop, train, and evaluate an artificial neural network for handwritten digit recognition.

**Project Description**

This project focused on building a neural network using TensorFlow and Keras to classify handwritten digits from the MNIST dataset.

The assignment explored neural network training, learning rate optimization, early stopping, model checkpointing, and performance monitoring using TensorBoard.

**Key Concepts and Techniques**

- Artificial Neural Networks
- Perceptrons
- Deep learning
- TensorFlow and Keras
- Dense neural network layers
- Learning rate optimization
- Early stopping
- ModelCheckpoint
- TensorBoard
- Training and validation performance

**Key Results**

| Evaluation Metric | Result |
| --- | ---: |
| Test Accuracy | 97.94% |
| Test Loss | 0.0799 |

**Key Learning Outcome**

This project helped me understand how neural networks learn complex patterns and how early stopping and model checkpointing can help manage overfitting and preserve the best-performing model.

I also learned how TensorBoard can be used to monitor training performance and visualize machine learning experiments.

**Business Applications**

- Image recognition
- Automated document processing
- Fraud detection
- Customer behavior prediction
- Demand forecasting

[Open Project 6 in Google Colab](https://colab.research.google.com/drive/1H_R0odHUpMWw41nog2oDJ1aSjw5ArTy8)

---

### Project 7 – Chapter 16: Natural Language Processing

**Objective**

Develop a Natural Language Processing model capable of classifying SMS messages as legitimate messages or spam.

**Project Description**

This project used the SMS Spam dataset from Hugging Face, containing 5,574 labeled messages.

Text preprocessing techniques were applied to clean and tokenize the messages. Bag-of-Words vectorization converted the text into numerical features, which were then used to train a neural network using TensorFlow and Keras.

The project also included a process flowchart and an interactive interface that allows users to enter an SMS message and receive a spam classification prediction.

**Key Concepts and Techniques**

- Natural Language Processing
- SMS spam classification
- Text cleaning
- Tokenization
- Stopword removal
- Lemmatization
- Bag-of-Words
- TensorFlow and Keras
- Neural network classification
- Confusion matrix
- Graphviz
- Interactive prediction interface

**Key Results**

| Evaluation Metric | Result |
| --- | ---: |
| Test Accuracy | 98.65% |
| Spam Precision | 98% |
| Spam Recall | 92% |
| Spam F1-score | 95% |

**Confusion Matrix Results**

| Actual Class | Predicted Ham | Predicted Spam |
| --- | ---: | ---: |
| Ham | 963 | 3 |
| Spam | 12 | 137 |

**Key Learning Outcome**

This project demonstrated how unstructured text can be transformed into numerical features and used to develop an effective classification model.

The interactive interface also demonstrated how a trained machine learning model can be integrated into a practical user-facing application.

**Business Applications**

- SMS and email spam filtering
- Cybersecurity
- Automated customer communication
- Content moderation
- Text classification

[Open Project 7 in Google Colab](https://colab.research.google.com/drive/1BXgy1iHkHxygIejCml4JNAHKYcTwu1c-)

---

## Project Performance Summary

| Project | Dataset | Primary Technique | Key Result |
| --- | --- | --- | --- |
| Project 1 | California Housing | Regression | RMSE-based model evaluation |
| Project 2 | MNIST | Binary Classification | 95.83% accuracy |
| Project 3 | Wine | Support Vector Machines | 97.78% test accuracy |
| Project 4 | Moons | Decision Trees and Ensemble Learning | 87.30% ensemble accuracy |
| Project 5 | MNIST | Dimensionality Reduction | 89.59% SGD accuracy after PCA |
| Project 6 | MNIST | Artificial Neural Networks | 97.94% test accuracy |
| Project 7 | SMS Spam | Natural Language Processing | 98.65% test accuracy |

*These results represent different datasets, models, and classification tasks and are not intended as direct comparisons between projects.*

---

## Real-World Business Applications

The techniques explored throughout this course can be applied to several business areas, including:

- **Finance:** Fraud detection, credit risk assessment, and predictive analytics.
- **Marketing:** Customer segmentation, customer churn prediction, and targeted marketing.
- **Real Estate:** Property valuation and market analysis.
- **Cybersecurity:** Spam detection and automated message classification.
- **Operations:** Process automation, demand forecasting, and operational efficiency.
- **Technology:** Image recognition, document processing, and intelligent applications.

These applications demonstrate how artificial intelligence can transform data into actionable insights and support informed business decisions.

---

## AI Statement

I used generative AI tools, including ChatGPT, as learning and development resources throughout this course. AI assistance helped me understand machine learning concepts, develop and review Python code, troubleshoot errors, interpret model evaluation metrics, and improve project documentation.

Generative AI was also used to assist with organizing this portfolio and summarizing the completed projects. The reported notebook performance metrics and visualizations are based on executed project outputs.

---

## Link to the Project Notebooks

All seven completed projects are organized in the following Google Drive folder:

**[Access All AI for Business Projects on Google Drive](https://drive.google.com/drive/folders/103zL7XgzFyA0UlzJZ9ZnuvuF8OVUM6xd?usp=drive_link)**

The folder contains the Machine Learning Review Word document and six Google Colab notebooks covering the remaining course projects.

---

## Conclusion

This portfolio represents my learning journey in applied artificial intelligence and machine learning. Through these seven projects, I developed a stronger understanding of data analysis, predictive modeling, algorithm optimization, deep learning, and natural language processing.

The knowledge and practical experience gained throughout this course provide a foundation for applying artificial intelligence to future academic, business, and technology challenges.

