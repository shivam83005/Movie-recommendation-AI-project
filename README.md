# 🎬 Movie Recommendation System

A Movie Recommendation Web App built using Python, Streamlit, Machine Learning, and TMDB API.  
This project recommends similar movies based on user selection using content-based filtering.

---

## 🚀 Features

- Movie recommendation system
- Fetches movie posters from TMDB API
- Content-based filtering
- Interactive web interface using Streamlit
- Fast and lightweight
- Machine Learning based recommendation engine

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- TMDB API
- Pickle (.pkl models)

---

## 📂 Project Structure

```bash
movie-rec/
│
├── app.py
├── main.py
├── requirements.txt
├── movies_metadata.csv
├── df.pkl
├── indices.pkl
├── tfidf.pkl
├── tfidf_matrix.pkl
├── .env
└── movies.ipynb


---

⚙️ Installation

1. Clone Repository

git clone https://github.com/your-username/movie-rec.git

2. Move Into Project Folder

cd movie-rec

3. Install Dependencies

pip install -r requirements.txt


---

🔑 Setup TMDB API Key

Create a .env file inside the project folder and add:

TMDB_API_KEY=your_api_key_here

Get API key from:

https://www.themoviedb.org/settings/api


---

▶️ Run Project

Using Streamlit

streamlit run app.py

OR

python main.py


---

🌐 Local Server

After running, open:

http://localhost:8501

or

http://127.0.0.1:8501

---

🤖 Machine Learning Approach

This project uses:

TF-IDF Vectorization

Cosine Similarity

Content-Based Recommendation


Movies are recommended based on similarity between movie metadata and descriptions.


---

📌 Future Improvements

User authentication

Collaborative filtering

Deep learning recommendations

Movie trailer integration

Dark mode UI



---

👨‍💻 Author

Shivam Singh


---

📜 License

This project is for educational and learning purposes.
