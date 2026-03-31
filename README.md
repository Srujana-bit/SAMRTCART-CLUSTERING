Smart Cart Clustering Project
📌 Overview
This project applies clustering techniques to analyze shopping cart data and identify meaningful customer segments. By grouping similar purchase patterns, businesses can better understand consumer behavior, optimize product placement, and design personalized marketing strategies.
🚀 Features
- Data Preprocessing: Cleaning and transforming raw cart data.
- Dimensionality Reduction: Using PCA to reduce complexity while preserving variance.
- Clustering Algorithms:
- KMeans with Elbow Method (WCSS)
- Silhouette Score Analysis
- Visualization: Elbow plots and silhouette score graphs to determine optimal cluster count.
🛠️ Technologies Used
- Python 3.x
- Scikit-learn (KMeans, PCA, metrics)
- Matplotlib & Seaborn (visualization)
- Pandas & NumPy (data handling)
📊 Methods
- Elbow Method:
- Compute Within-Cluster Sum of Squares (WCSS).
- Identify the "elbow point" where adding clusters no longer improves fit significantly.
- Silhouette Score:
- Evaluate cluster separation quality.
- Higher scores indicate better-defined clusters.
📂 Project Structure
SAMRTCART-CLUSTERING/
│── data/                # Raw and processed datasets
│── notebooks/           # Jupyter notebooks for experiments
│── src/                 # Source code (clustering, preprocessing)
│── README.md            # Project documentation


▶️ How to Run
- Clone the repository:
git clone https://github.com/Srujana-bit/SAMRTCART-CLUSTERING.git
cd SAMRTCART-CLUSTERING
- Install dependencies:
pip install -r requirements.txt
- Run the notebook or script:
python src/clustering.py


📈 Results
- Optimal cluster count determined using Elbow Method and Silhouette Score.
- Visualizations help interpret customer segments.
- Insights can be applied to recommendation systems and market basket analysis.
  
