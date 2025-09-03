# Zero-Shot Text Classification of Tweets

## Description
This project demonstrates the application of zero-shot text classification to categorize unlabeled tweets into predefined categories without the need for a labeled training dataset. The process involves data cleaning, normalization, translation from Indonesian to English, and finally, classification using a pre-trained zero-shot classification model.

## Installation
To run this project, you need to install the necessary libraries. You can do this by executing the following commands in your environment:

```bash
pip install deep-translator
pip install tqdm
pip install transformers
```

## Usage
The project is implemented as a Jupyter Notebook. Follow the steps in the notebook to:
1. Load the dataset from the specified CSV file.
2. Clean and normalize the text data.
3. Translate the normalized text from Indonesian to English using the `deep-translator` library.
4. Initialize the zero-shot classification pipeline using the specified Hugging Face model.
5. Define the candidate labels for classification.
6. Apply the classification function to the translated text data to assign a category to each tweet.
7. The results, including the original text, translated text, and the assigned classification label, will be available in the DataFrame.

## Data
The dataset used in this project is an unlabeled collection of tweets stored in a CSV file named `dataset_unlabeled.csv`. The notebook performs initial preprocessing steps on this data, including removing special characters, numbers, punctuation, and normalizing colloquial terms using a provided lexicon. The relevant columns are 'IDText' and 'Text'.

## Models
Two main models are used in this project:
*   **Translation Model:** `google-t5/t5-small` from the `deep-translator` library is used to translate the Indonesian tweets to English.
*   **Zero-Shot Classification Model:** `tasksource/deberta-small-long-nli` from the Hugging Face `transformers` library is used to perform the zero-shot classification on the translated text.

## Results
The output of the classification process is a DataFrame that includes the original tweet ID and text, the translated text, and the assigned classification label from the defined candidate labels (Ideology, Politics, Economy, Social Culture, Defense and Security, Natural Resources, Geography, Demographics). These results provide insights into the topical content of the unlabeled tweets.