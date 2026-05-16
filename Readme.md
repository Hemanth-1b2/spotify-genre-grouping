# Spotify Genre Grouping Project

## Project Overview

This project focuses on Spotify Songs Genre Segmentation using Machine Learning techniques. The goal of the project is to group similar songs together based on their audio features and build a basic recommendation system.

Spotify uses recommendation algorithms to suggest songs to users. In this project, clustering techniques are used to identify similar songs and organize them into groups.

---

## Dataset Used

The dataset contains Spotify song features such as:

- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo
- Playlist Genre
- Playlist Name

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Algorithm

### KMeans Clustering

KMeans clustering is used to group songs with similar audio characteristics into clusters.

### PCA (Principal Component Analysis)

PCA is used to reduce dimensions and visualize clusters in 2D format.

---

## Project Workflow

### 1. Data Preprocessing
- Removed missing values
- Removed duplicate values
- Selected important features
- Scaled numerical data

### 2. Exploratory Data Analysis
Various plots were created to analyze:
- Genre distribution
- Danceability
- Energy
- Acousticness
- Tempo
- Valence

### 3. Correlation Matrix
A heatmap was generated to identify relationships between features.

### 4. Clustering
- Elbow method used to find optimal clusters
- KMeans clustering model built
- Songs grouped into clusters

### 5. Visualization
- PCA visualization used to display clusters
- Clusters plotted according to playlist genres and playlist names

### 6. Recommendation System
A simple recommendation function was created to recommend songs from the same cluster.

---

## Project Outputs

- Data preprocessing completed
- Multiple visualizations generated
- Correlation matrix displayed
- Song clusters identified
- PCA cluster visualization created
- Recommendation system implemented
- Final clustered dataset exported

---

## Files Included

- spotify_output.ipynb
- spotify dataset.csv
- spotify_clustered_output.csv
- README.md
- requirements.txt

---

## Future Improvements

- Improve recommendation accuracy
- Use Deep Learning models
- Build web application using Flask or Streamlit
- Deploy the project online

---

## Conclusion

This project successfully demonstrates how machine learning clustering techniques can be used for Spotify song genre segmentation and recommendation systems.
