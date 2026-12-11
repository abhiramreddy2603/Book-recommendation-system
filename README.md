# Book Recommendation System – BOOKIE

A Machine Learning-based Book Recommendation System that suggests books based on user reading history and preferences.

**Live Application:** [BOOKIE – Book Recommendation System](https://book-recommendation-system-sa78wkppmiscr8oyxxswz5.streamlit.app/)

## Project Objective

The objective is to generate useful features from book-related datasets and recommend books according to individual users' preferences and reading history.

## Datasets

The project uses three datasets:

- **Users:** User IDs and demographic information such as location and age.
- **Books:** Book details including ISBN, title, author, publication year and publisher.
- **Ratings:** User ratings for books, including explicit ratings and implicit feedback.

The deployed application uses a processed catalogue containing **2,993 books**.

## Recommendation Approach

The application uses a content-based recommendation approach with a popularity-based fallback.

1. Builds reader profiles using previously rated books.
2. Identifies highly rated books (rating of 8 or above).
3. Uses TF-IDF feature vectors to represent book information.
4. Calculates cosine similarity to identify similar books.
5. Excludes books already present in the reader's rating history.
6. Uses popularity-based recommendations when sufficient highly rated reading history is unavailable.

## Streamlit Application

The interactive application allows users to:

- Select reader profiles.
- Discover personalized book recommendations.
- Explore books by estimated topic categories.
- Search books by title, author or publisher.
- Browse popular books.
- Save books to favourites.
- View reading insights and rating distribution.

## Run Locally

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## Technologies Used

Python, Pandas, NumPy, SciPy, Scikit-learn, TF-IDF, Cosine Similarity, Cloudpickle and Streamlit.

## Project Context

Completed as a collaborative team project as part of the **ExcelR Data Science Training Programme**.

The project demonstrates the application of content-based recommendation techniques to personalized book discovery.
