# 🎬 Netflix Movies Data Analysis  
A complete end-to-end Data Science exploration of the Netflix Movies Dataset.

---

## 📌 Overview  
This project performs a comprehensive analysis of **Netflix’s movie dataset**, uncovering trends related to genres, popularity, viewer preferences, and release patterns over the years.

The workflow includes:  
- Data Cleaning  
- Data Preprocessing  
- Exploratory Data Analysis (EDA)  
- Data Visualization  
- Insight Extraction  

The objective is to transform raw movie data into **clear, meaningful insights** that explain what types of content perform well on Netflix.

---

## 🎯 Why This Analysis?  
With thousands of movies on Netflix, identifying patterns helps answer questions like:

- Which genres dominate?  
- What does the audience prefer?  
- Which years had the highest number of releases?  
- Which movies gained the most/least popularity?  

This analysis provides a **data-driven understanding** of content performance and audience taste trends.

---

## 🛠️ Technologies Used  

| Library | Purpose |
|--------|---------|
| **Pandas** | Data cleaning & manipulation |
| **NumPy** | Numerical operations |
| **Matplotlib** | Core visualizations |
| **Seaborn** | Statistical plotting |

---

## 🔍 Steps Performed  

### **1️⃣ Data Loading & Initial Inspection**  
- Imported dataset with Pandas  
- Checked for missing values, duplicates, data types, and basic statistics  

### **2️⃣ Data Cleaning**  
- Removed irrelevant columns: `Overview`, `Original_Language`, `Poster_URL`  
- Cleaned whitespace issues in `Genre` field  
- Removed duplicate entries  
- Converted release dates to **year-only integer format**  
- Split multi-genre entries using:  
  - `str.split()`  
  - `explode()`  

This expanded the dataset from **9,827 → 25,552 rows**, improving the accuracy of genre-level insights.

### **3️⃣ Data Preprocessing**  
- Standardized text formatting  
- Categorized movies based on rating (`Vote_Average`)  
- Sorted and prepared data for visual analysis  

### **4️⃣ Exploratory Data Analysis (EDA)**  
Visualizations include:  
- Genre frequency distribution  
- Popularity rankings  
- Rating distributions  
- Year-wise release trends  
- Genre-specific popularity insights  

---

## ⭐ Key Insights  

- 🎭 **Top Genres:** Drama and Comedy dominate Netflix’s movie library  
- 📅 **Peak Release Years:** 2019–2021 saw the highest number of movie releases  
- 🔥 **Most Popular Movie:** Identified using the popularity metric  
- 📉 **Least Popular Movie:** Movies with minimal engagement identified  
- ⭐ **Rating Categories:** Movies grouped into Low, Medium, and High ratings  
- 🎬 **Exploded Genres Provided Clarity:** Multi-genre expansion led to deeper insights  

---

## 📁 Project Structure  

Netflix-Data-Analysis/
│
├── Netflix Data Analysis.ipynb
├── dataset/
│   └── netflix_titles.csv
├── assets/
│   ├── highest_movies.png
│   ├── genre_distribution.png
│   └── movies_per_year.png
├── Netflix Data Analysis Demo.mp4
└── README.md


---

## 🎥 Demo Video  
[▶ Click here to watch the demo](./Netflix%20Data%20Analysis%20Demo.mp4)

---

## 📊 Visual Summary of Insights  

### 🎯 Which year had the highest number of movie releases?
![Movies Per Year](assets/movies_per_year.png)

### 🎭 Most Popular Genre
![Popular Genre](assets/genre_distribution.png)

---

## 🚀 How to Run This Project  

```bash
# 1️⃣ Clone the repository  
git clone https://github.com/your-username/Netflix-Data-Analysis.git

# 2️⃣ Install required libraries  
pip install pandas numpy matplotlib seaborn

# 3️⃣ Open the notebook  
jupyter notebook "Netflix Data Analysis.ipynb"

🙌 Conclusion

This project showcases practical experience in data cleaning, preprocessing, visualization, and insight extraction. It demonstrates core Data Science skills while uncovering meaningful trends hidden within Netflix’s movie catalog.
