# 📚 Book Recommender System

A Machine Learning-based Book Recommendation System built using **Python**, **Flask**, and **Collaborative Filtering**. This web application recommends books similar to a user's selected book using cosine similarity on user ratings.

## 🌐 Live Demo

🔗 https://book-recommender-system-liuh.onrender.com

---

## 📖 Overview

This project recommends books based on user preferences using Collaborative Filtering. It analyzes user-book rating patterns and suggests books that are most similar to the selected title.

The application provides:

- 📚 Popular Books section
- 🔍 Search any available book
- 🤖 Personalized book recommendations
- ⭐ Book ratings
- 👤 Author information
- 🖼️ Book cover images

---

## 🚀 Features

- Interactive web interface using Flask
- Top popular books display
- Book recommendation based on similarity
- Collaborative Filtering recommendation engine
- Clean and responsive UI
- Fast recommendation generation

---

## 🛠️ Tech Stack

### Backend
- Python
- Flask

### Machine Learning
- Pandas
- NumPy
- Scikit-learn
- Cosine Similarity

### Frontend
- HTML
- CSS
- Bootstrap

### Deployment
- Render

---

## 📂 Dataset

This project uses the **Book Recommendation Dataset** from Kaggle, which includes three datasets:

- 📚 Books
- 👤 Users
- ⭐ Book Ratings

The dataset is used to build a collaborative filtering recommendation system based on user ratings.

**Dataset Source:**
https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset

---

## ⚙️ Project Structure

```
book-recommender-system/
│
├── templates/
│   ├── index.html
│   └── recommend.html
│
├── app.py
├── Procfile
├── requirements.txt
├── books.pkl
├── popular.pkl
├── pt.pkl
├── similarity_scores.pkl
└── README.md
```

---

## 🧠 Recommendation Algorithm

The recommendation system follows these steps:

1. Load processed datasets.
2. Create a User-Book Pivot Table.
3. Compute Cosine Similarity.
4. Find the most similar books.
5. Return the top recommendations.

---

## 💻 Installation

Clone the repository

```bash
git clone https://github.com/Sayan-Shaw11/book-recommender-system.git
```

Move into the project

```bash
cd book-recommender-system
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Flask application

```bash
python app.py
```

Open your browser

```
http://127.0.0.1:5000/

```

## 👨‍💻 Author

**Sayan Shaw**

GitHub: https://github.com/Sayan-Shaw11

---

## ⭐ Show your support

If you found this project useful, consider giving it a ⭐ on GitHub.
