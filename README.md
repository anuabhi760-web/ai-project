# AI Projects

This repository contains two beginner-friendly Machine Learning projects developed using Python and Scikit-learn. These projects demonstrate the implementation of recommendation systems and predictive analytics using real-world concepts.

##  Project 1: Movie Recommendation System

### Overview
The Movie Recommendation System suggests movies to users based on their preferences. It implements two popular recommendation techniques:

- **Content-Based Filtering** – Recommends movies based on similar genres using TF-IDF and Cosine Similarity.
- **Collaborative Filtering** – Recommends movies based on user ratings and similarities between users.

### Features
- Movie recommendations based on genres
- User-based collaborative filtering
- Cosine similarity for measuring similarity
- Simple and easy-to-understand implementation
- Beginner-friendly Python code

### Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn

### Algorithms
- TF-IDF Vectorization
- Cosine Similarity
- User-Based Collaborative Filtering

### Future Improvements
- Hybrid Recommendation System
- Matrix Factorization (SVD)
- Deep Learning-based Recommendations
- Integration with MovieLens or TMDb datasets
- Web application using Flask or Django

---

##  Project 2: Stock Price Predictor

### Overview
The Stock Price Predictor forecasts stock closing prices using historical stock market data. The project uses Linear Regression to learn relationships between stock features and predict future prices.

### Features
- Downloads historical stock data
- Data preprocessing and feature selection
- Linear Regression model training
- Stock price prediction
- Model evaluation using MSE and R² Score
- Visualization of actual vs predicted prices

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- yFinance

### Algorithms
- Linear Regression

### Future Improvements
- Random Forest Regression
- XGBoost
- LSTM Neural Networks
- Technical Indicators (RSI, MACD, Moving Average)
- Real-time stock prediction dashboard

---

##  Repository Structure

```
Machine-Learning-Projects/
│
├── Movie-Recommendation-System/
│   ├── movie_recommendation.py
│   ├── dataset.csv
│   └── README.md
│
├── Stock-Price-Predictor/
│   ├── stock_price_predictor.py
│   ├── README.md
│
└── README.md
```

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Machine-Learning-Projects.git
```

Navigate to the project directory:

```bash
cd Machine-Learning-Projects
```

Install the required packages:

```bash
pip install pandas numpy matplotlib scikit-learn yfinance
```

---

##  How to Run

### Movie Recommendation System

```bash
python movie_recommendation.py
```

### Stock Price Predictor

```bash
python stock_price_predictor.py
```

---

##  Sample Outputs

### Movie Recommendation System
- Recommends similar movies based on genres.
- Suggests movies using collaborative filtering from user ratings.

### Stock Price Predictor
- Predicts stock closing prices.
- Displays Actual vs Predicted Price graph.
- Evaluates model using Mean Squared Error (MSE) and R² Score.

---

##  Learning Outcomes

Through these projects, you will learn:

- Data preprocessing using Pandas
- Feature engineering
- Recommendation system techniques
- Linear Regression
- Cosine Similarity
- Model evaluation
- Data visualization
- Working with real-world datasets

---

##  Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

---


**Abhishek K R**

If you found these projects helpful, consider giving this repository a ⭐ on GitHub!
