I built a content-based movie recommender using NLP techniques like stemming and vectorization, and used cosine similarity to recommend top 5 similar movies via a Streamlit web app.

🔹 1. Objective

The goal was to build a Movie Recommendation System that suggests similar movies based on user input using a content-based filtering approach.

🔹 2. Dataset Used
TMDB 5000 Movies dataset
Two files:
tmdb_5000_movies.csv
tmdb_5000_credits.csv

These were merged using the title column.

🔹 3. Data Preprocessing

Steps performed:

Merged datasets
Selected important columns:
movie_id, title, overview, genres, keywords, cast, crew
Removed null values
Removed duplicates
🔹 4. Feature Engineering

Converted complex JSON-like columns into usable format:

Extracted:
Genres
Keywords
Top 3 cast members
Director from crew

Then combined everything into one column:

tags = overview + genres + keywords + cast + crew
🔹 5. Text Processing (NLP)
Converted text to lowercase
Removed spaces between words
Applied stemming using NLTK

👉 Example:

"running" → "run"
🔹 6. Vectorization

Used:

CountVectorizer(max_features=5000, stop_words='english')

This converts text into numerical vectors (Bag of Words model).

🔹 7. Similarity Calculation

Used:

cosine_similarity(vectors)

👉 This creates a similarity matrix

Size: ~5000 × 5000
Each value = similarity score between two movies
🔹 8. Recommendation Logic

Steps:

Find selected movie index
Get similarity scores
Sort in descending order
Pick top 5 similar movies
🔹 9. Model Saving

Saved using pickle:

movie_dict.pkl   → movie data
similarity.pkl   → similarity matrix

This avoids recomputation every time.

🔹 10. Streamlit App

Built a UI using Streamlit:

Dropdown to select movie
Button to trigger recommendation
Displays top 5 recommended movies
🔹 11. Overall Approach (Important for interviews)

This is a Content-Based Recommendation System:
Uses movie metadata instead of user behavior
Finds similarity based on features (genre, cast, keywords, etc.)
Uses NLP + cosine similarity
Uses movie metadata instead of user behavior
Finds similarity based on features (genre, cast, keywords, etc.)
Uses NLP + cosine similarity
