\# NLP PDF Processing Assignment



\## Project Overview



This project is based on Natural Language Processing (NLP) techniques applied to a large PDF document. The purpose of this assignment is to extract text from a PDF file and perform different preprocessing and feature extraction tasks using Python.



The selected PDF for this project is the book \*\*“100 Ways to Motivate Yourself”\*\*. The project includes text extraction, regex-based preprocessing, stop word removal, stemming, One Hot Encoding, TF-IDF feature extraction, and visualization using Plotly.



\---



\## PDF Reading and Text Extraction



In this part of the project, the PDF file was loaded using Python and text was extracted from all pages of the document. The total number of pages was displayed along with sample extracted text from the book.



\---



\## Text Preprocessing



Several preprocessing techniques were applied to clean and prepare the extracted text for NLP tasks.



The following preprocessing steps were performed:



\- Converted text into lowercase

\- Removed numbers using regex

\- Removed special characters using regex

\- Removed extra spaces using regex

\- Removed punctuation

\- Tokenized text into words

\- Removed stop words

\- Counted stop words removed

\- Counted valid words after stop word removal



Regex patterns used in the project:



```python

r'\\d+'

r'\[^a-z\\s]'

r'\\s+'



\##**Stemming and Lemmatization**



After preprocessing, stemming was applied using PorterStemmer to reduce words to their root forms. Lemmatization was also applied to obtain meaningful base words from the processed text.



\##Feature Extraction

\##One Hot Encoding



One Hot Encoding was applied to convert words into binary vector representation. The encoded output was displayed in tabular format using pandas.



\##TF-IDF



TF-IDF (Term Frequency - Inverse Document Frequency) was applied to identify important words in the document. TF-IDF feature names and values were displayed in tabular form.



\##Visualization



A scatter plot of TF-IDF values was created using Plotly. The graph visualizes words and their TF-IDF scores with proper axis labels and title.



\##Libraries Used

Python

pypdf

pandas

nltk

scikit-learn

plotly

re

Installation



Install the required library before running the notebook:



pip install pypdf

How to Run the Project

Upload the PDF file in Kaggle or place it in the project folder

Open the notebook

Run all cells step by step

Check outputs generated after each section

Outputs Included



The notebook contains outputs for:



PDF reading output

Total number of pages

Sample extracted text

Regex preprocessing output

Stop word count

Valid word count after preprocessing

Stemming output

Lemmatization output

One Hot Encoding output

TF-IDF output

Plotly scatter plot output

Dataset



Book Used: 100 Ways to Motivate Yourself



Screenshots Included



The repository contains screenshots for:



PDF reading output

Total pages output

Sample extracted text

Regex preprocessing output

Stop word count

Valid word count

Stemming output

Lemmatization output

One Hot Encoding output

TF-IDF output

Plotly scatter plot

GitHub repository proof

Kaggle notebook execution proof

Conclusion



This project helped in understanding the complete NLP workflow including PDF text extraction, preprocessing, feature extraction, and visualization using Python and different NLP libraries.











