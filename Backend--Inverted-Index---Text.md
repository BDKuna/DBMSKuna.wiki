Here we will explain the algorithm to preprocess a big number of texts to make queries by similarity.

# Dataset

We choose the dataset [www.kaggle.com/datasets/cryptexcode/mpst-movie-plot-synopses-with-tags](MPST: Movie Plot Synopses with Tags). It has a big compendium of movies with sinopsis which would help us to verify easily if the algorithm is going well.

# Preprocessing

# InvertedFile

We got the BOW for a doc $D$, so we will save it in an inverted way. It means that for each word $w_i$ from BOW, we save the id of $D$ and frequency of $w_i$ in $D$. They are stored in a bucket, we have to be sure that the bucket doesn't pass a limit. Remember that it allows to search them easily (Fixed-length format files). 

# InvertedIndex

Now for make queries, we need to search over all documents that has a specific word. Since InvertedFile has words and docs, we need to sort them to improve time searching




