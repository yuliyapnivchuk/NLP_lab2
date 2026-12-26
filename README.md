# Assignment Objective:

Train Word2Vec, FastText, and GloVe models on the IMDb dataset.

Compare the vector representations of different words from this dataset with each other for each model.

Identify which words are closest to randomly selected movie-related words.

Compare the results across models and draw conclusions about their effectiveness.

# Tasks:

## Data Preparation:

1. Download and extract the IMDb movie review dataset.
2. Perform text preprocessing:
3. Convert all text to lowercase.
4. Remove punctuation and special characters.
5. Optional: Remove stop words and perform stemming or lemmatization (to compare models trained on raw data and lemmatized data).

## Model Training:

### Word2Vec:

[Documentation](https://radimrehurek.com/gensim/auto_examples/tutorials/run_word2vec.html)

- Use the Gensim library to train a Word2Vec model on the prepared dataset.
- Set parameters such as vector size, context window, minimum word frequency, etc.

### FastText:

[Documentation](https://radimrehurek.com/gensim/auto_examples/tutorials/run_fasttext.html)

- Train a FastText model on the same dataset using Gensim or the official FastText library.

### GloVe:

[Documentation](https://radimrehurek.com/gensim/auto_examples/tutorials/run_fasttext.html)

- Use the official GloVe implementation or third-party libraries to train the model on the dataset.
- If training requires too many resources, you can use a pre-trained GloVe model, for example, from torchtext. (This is my recommendation; use the code from the lecture notebook.)

## Word Vector Comparison:

1. Select a set of words from the dataset, for example: "film", "director", "actor", "screenplay", "cinematography".
2. Obtain the vectors of the selected words for each model.
3. Calculate the cosine similarity between word vectors within each model.
4. Compare the results across models.

## Nearest Word Analysis:

1. Select random movie-related words, for example: "thriller", "comedy", "oscar", "blockbuster".
2. For each selected word, find the top 10 nearest words using each model.
3. Analyze which words appear in the lists and compare the results across models.

## Vector Visualization (Optional):

1. Reduce the dimensionality of the vectors to 2D or 3D using t-SNE or PCA.
2. Plot the positions of words in the vector space for each model.
3. Compare the visualizations and draw conclusions about word clustering and distribution.
