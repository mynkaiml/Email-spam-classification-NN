# Email spam classification

[Open the notebook](Email_classification.ipynb) to follow an email from raw text to a spam probability. I used NLTK for text preprocessing, scikit-learn for TF-IDF and Keras for the classifier.

## Data and setup

Place `spam_Emails_data.csv` beside the notebook. The dataset is external. It needs a `text` column and a `label` column containing `Ham` or `Spam`. After dropping rows with missing text, the saved run contains 102,159 ham messages and 91,691 spam messages.

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn nltk scikit-learn tensorflow
python -m nltk.downloader punkt punkt_tab stopwords
python -m jupyterlab
```

**Memory use.** The notebook converts 5,000 TF-IDF features to a dense array. At the full dataset size this array alone takes about 7.2 GiB with 64-bit floats. To explore the steps on a laptop, start with a smaller sample after loading the CSV.

## How it works

1. Inspect the class balance and compare message lengths.
2. Lowercase and tokenize the text, remove stop words and apply Porter stemming.
3. Convert cleaned messages into TF-IDF vectors.
4. Train a dense network with 128, 64 and 32 hidden units and a sigmoid output.
5. Use a probability threshold of 0.5 and inspect precision, recall and F1 for spam.

## Reading the results

The current notebook fits the TF-IDF vocabulary before splitting the data. That lets the test messages influence the features. For a clean evaluation, split the messages first, fit the vectorizer on the training set and use only `transform` on the test set.

For a simpler text classifier, see the [SMS spam exercise](https://github.com/mynkaiml/CODSOFT/tree/main/Spam-Detection).
