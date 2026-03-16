# Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose of the Lab
The purpose of this lab was to explore and compare two major clustering techniques: Hierarchical Clustering and DBSCAN, using the Wine dataset. By standardizing the features, visualizing cluster structures, and experimenting with different parameters, the lab aimed to show how each algorithm groups data, handles noise, and reveals underlying patterns in chemical composition measurements. This hands‑on approach helps build intuition for when and why certain clustering methods are more effective.

---

## Key Insights
A major insight from the lab is that hierarchical clustering naturally aligns with the Wine dataset’s structure, revealing three clear clusters that correspond to the known wine cultivars. The dendrogram made these relationships easy to interpret. DBSCAN, on the other hand, demonstrated how density‑based clustering behaves: with certain parameter settings, it successfully identifies dense regions, but with others, such as the initial `eps=1.5`, it labeled all points as noise. This highlighted how sensitive DBSCAN is to parameter tuning and how different algorithms reveal different aspects of the same dataset.

---

## Challenges & Decisions
The biggest challenge involved selecting appropriate parameters, especially for DBSCAN. Small `eps` values produced excessive noise, while larger values merged clusters too aggressively. Deciding on the right number of clusters for hierarchical clustering also required interpretation of the dendrogram and scatter plots. These decisions reinforced the importance of iterative experimentation, visualization, and understanding the dataset’s density and structure before settling on a final clustering approach.

---

## Conclusion
Overall, the lab demonstrated that no single clustering algorithm is universally superior, each has strengths that depend on the data and the analytical goal. Hierarchical clustering excelled at revealing the natural grouping of wine samples, while DBSCAN provided valuable insight into density patterns and outlier detection. Together, they offered a deeper understanding of how clustering techniques uncover structure in real‑world datasets and why thoughtful parameter selection is essential for meaningful results.
