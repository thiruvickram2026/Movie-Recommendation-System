# Movie Recommendation System

A content-based movie recommendation system built with Python, Pandas, and Scikit-learn using the TMDB 5000 Movie Dataset. Given a movie title, it recommends the top 5 similar movies based on plot overview, genres, keywords, top cast members, and director.

## How It Works
1. **Data Loading & Merging:** Loads `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv`, merges them on `title`, and drops incomplete rows.
2. **Feature Engineering:** Extracts genres, keywords, top 3 cast members, and the director, normalizes names into single tokens, and combines them with the plot overview into a single `tags` column.
3. **Vectorization & Similarity:** Uses `CountVectorizer` (top 5,000 features, English stop words removed) to convert movie tags into numerical vectors and computes pairwise similarity with `cosine_similarity`.
4. **Recommendation Engine:** Sorts movies by similarity score for a given input title (case-insensitive) and returns the top 5 closest matches.

## Tech Stack
- **Python**
- **Pandas & NumPy** (data manipulation)
- **Scikit-learn** (`CountVectorizer`, `cosine_similarity`)
- **Google Colab** (notebook environment)

## Dataset
- **TMDB 5000 Movie Dataset** (`tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` from Kaggle)

## Example Output
- **Input:** `Avatar` -> Recommends similar sci-fi/action titles such as *Titan A.E.*, *Small Soldiers*, *Independence Day*, *Ender's Game*, and *Aliens vs Predator: Requiem*.
- **Input:** `The Dark Knight` -> Recommends Batman titles such as *The Dark Knight Rises*, *Batman Begins*, *Batman Returns*, *Batman Forever*, and *Batman & Robin*.
