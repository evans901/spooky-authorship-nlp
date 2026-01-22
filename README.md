# Spooky Authorship NLP (Spark)

Authors: Benjamin Evans, Rohan Enagala, Cody Viscardis, Nicholas Dubauskas

Notebooks: `spooky_authorship_spark_part1.ipynb`, `spooky_authorship_spark_part2.ipynb`

What’s inside:
- PySpark text pipeline for authorship clustering (Spooky Author Identification dataset).
- Tokenizer + StopWordsRemover, CountVectorizer/IDF, normalization, and KMeans clustering.
- Quick EDA on document lengths and vocabulary; clustering evaluation with the Spark `ClusteringEvaluator`.

Run it:
- Install: `pip install pyspark`.
- Provide the spooky dataset CSV in the notebook’s expected path or adjust the loader.
- Execute cells to reproduce preprocessing and clustering; swap KMeans for GMM/HDBSCAN or tune `k` to compare cluster quality.
