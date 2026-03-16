# 🎬 Netflix Movie Analysis using Python

This project performs **exploratory data analysis (EDA)** on a movie dataset from **The Movie Database (TMDB)** to understand trends in Netflix movie releases.
Using **Python, Pandas, and Matplotlib**, the project extracts meaningful insights about movie genres, popularity, ratings, and release patterns.

The goal of this project is to demonstrate **data cleaning, analysis, and visualization skills** commonly used in data science workflows.

---

# 📂 Dataset

The dataset used in this project is **`mymoviedb.csv`**, which contains information about various movies such as:

* Movie Title
* Release Date
* Overview
* Popularity Score
* Vote Count
* Vote Average
* Original Language
* Genre
* Poster URL

This dataset is sourced from **TMDB (The Movie Database)**.

---

# 🎯 Project Objectives

The main objective of this project is to analyze Netflix movie data and answer important questions such as:

* Which genres dominate Netflix movie releases?
* Which movies have the highest popularity?
* Which movies receive the highest audience ratings?
* How has the number of movie releases changed over the years?

---

# 🔍 Key Questions Explored

### 1️⃣ Most Frequent Movie Genre

Analysis shows that **Drama** is the most frequently occurring genre in the dataset.

### 2️⃣ Movie with the Highest Vote Average

The movie **"Kung Fu Master Huo Yuanjia"** achieved the highest vote average of **10.0**, although it has a very small number of votes.

### 3️⃣ Movie with the Highest Popularity

The most popular movie in the dataset is **"Spider-Man: No Way Home"**, with a popularity score above **5000**.
Its genres include **Action, Adventure, and Science Fiction**.

### 4️⃣ Movie with the Lowest Popularity

Movies with very low popularity scores tend to be **lesser-known or niche titles**.

### 5️⃣ Year with the Most Movie Releases

The analysis shows that **2022** had the highest number of movie releases in the dataset.

---

# 🛠️ Technologies Used

* **Python**
* **Pandas** – Data cleaning and manipulation
* **Matplotlib** – Data visualization
* **Jupyter Notebook / VS Code**

---

# ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/netflix-movie-analysis.git
cd netflix-movie-analysis
```

Install required dependencies:

```bash
pip install pandas matplotlib
```

---

# ▶️ How to Run the Project

1. Download or place the dataset **`mymoviedb.csv`** inside the project folder.
2. Open the notebook **`my_analysis.ipynb`** using:

   * Jupyter Notebook
   * VS Code
3. Run the notebook cells sequentially.
4. The analysis will generate insights and visualizations.

---

# 📊 Example Analysis Code

Load the dataset:

```python
import pandas as pd

df = pd.read_csv("mymoviedb.csv", engine="python")
```

Convert popularity to numeric:

```python
df["Popularity"] = pd.to_numeric(df["Popularity"], errors="coerce")
```

Extract release year:

```python
df["Year"] = pd.to_datetime(df["Release_Date"], errors="coerce").dt.year
```

Find the most popular movie:

```python
df.sort_values("Popularity", ascending=False).head(1)
```

---

# 📈 Visualizations Included

The project includes several visualizations to better understand the data:

* 📊 Histogram of movie popularity distribution
* 📅 Bar chart of movies released per year
* 🎭 Genre frequency analysis

These visualizations help reveal patterns in **movie trends and audience engagement**.

---

# 🚀 Future Improvements

Possible enhancements for this project include:

* Genre-wise popularity comparison
* Correlation analysis between vote count and popularity
* Language distribution of movies
* Interactive visualizations using **Plotly or Seaborn**

---

# 🤝 Contributing

Contributions are welcome!

If you would like to improve this project:

1. Fork the repository
2. Create a new branch
3. Submit a pull request

---

# 📜 License

This project is created for **educational and portfolio purposes**.
The dataset is sourced from **TMDB (The Movie Database)**.
