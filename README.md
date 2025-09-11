# Amazon Product Recommendation System

## Overview
The **Amazon Product Recommendation System** is designed to suggest products to users based on their historical preferences and interactions.  
Recommendation systems are widely used in e-commerce platforms like Amazon to improve customer experience, engagement, and sales.  

This project explores **collaborative filtering** and **model-based approaches** to build an efficient recommendation engine.

---

## Project Structure
- **amazon-product-recommendation-system.ipynb**  
  - Data loading and preprocessing  
  - Exploratory Data Analysis (EDA)  
  - Building recommendation models:  
    - **User-User Collaborative Filtering**  
    - **Item-Item Collaborative Filtering**  
    - **Matrix Factorization / Model-based methods**  
  - Evaluation using metrics like **Precision@K, Recall@K, RMSE**  
  - Generating final recommendations for users  

---

## Results
- Implemented **User-User CF** to capture similarity in user behavior.  
- Implemented **Item-Item CF** to suggest similar products.  
- Built and optimized a **model-based recommendation system** for better scalability.  
- Improved recommendation quality (e.g., higher Recall and F1 score compared to baseline).  

---

## Installation & Requirements
Install required Python libraries before running the notebook:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy surprise jupyter
