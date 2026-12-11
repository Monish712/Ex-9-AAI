<H3>ENTER YOUR NAME :PAKANATI MONISH</H3>
<H3>ENTER YOUR REGISTER NO.: 212224240109</H3>
<H3>EX. NO.9</H3>
<H3>DATE:09.12.2026</H3>
<H1 ALIGN =CENTER>Implementation of Text  Summarization</H1>
<H3>Aim: to perform automatic text summarization using Natural Language Processing (NLP) techniques. </H3> 
 <BR>
<h3>Algorithm:</h3>
Step 1 Import necessary libraries for natural language processing tasks.<BR>
Step 2: Download NLTK resources, including the punkt tokenizer and stopwords.<BR>
Step 3: Define Text Preprocessing Function to tokenize, remove stopwords, and perform stemming.<BR>
Step 4: Define the Text Summarization Function using a simple frequency-based approach.<br>
    - Calculate the frequency of each word in the preprocessed text.<br>
    - Calculate a score for each sentence based on the sum of word frequencies.<br>
    - Select the top N sentences with the highest scores to form the summary.<br>
Step 5: Construct the main program to read the paragraph  and perform text summarization<br>
      - Generate and print the original text.<br>
      - Generate and print the text summary using the  Text Summarization function<br>
<H3>Program:</H3>

```
# Step 1: Import libraries
!pip install nltk

import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize, sent_tokenize
from nltk.stem import PorterStemmer

# Step 2: Download resources
nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')

# Step 3: Preprocessing function
def preprocess_text(text):
    words = word_tokenize(text)
    stop_words = set(stopwords.words('english'))
    words = [w for w in words if w.lower() not in stop_words and w.isalnum()]

    stemmer = PorterStemmer()
    words = [stemmer.stem(w) for w in words]
    return words

# Step 4: Summarization function
def generate_summary(text):
    sentences = sent_tokenize(text)
    words = preprocess_text(text)
    freq = nltk.FreqDist(words)

    scores = {}
    for sentence in sentences:
        scores[sentence] = sum(
            freq[word] for word in word_tokenize(sentence.lower())
            if word in freq
        )

    summary = sorted(scores, key=scores.get, reverse=True)[:3]
    return ' '.join(summary)

# Step 5: Main program
text = """Natural Language Processing helps computers understand human language.
It is a branch of Artificial Intelligence.
Text summarization reduces long documents into short summaries.
NLP is used in chatbots and translation."""

print("Original Text:")
print(text)

print("\nSummary:")
print(generate_summary(text))

```

<H3>Output</H3>
<img width="1170" height="332" alt="image" src="https://github.com/user-attachments/assets/65e5ba74-3c23-412f-90f8-252f241d211b" />


<H3>Result:</H3>
Thus ,the program to perform the Text summarization is executed sucessfully.


