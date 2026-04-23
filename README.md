# Overview
This project performs basic Natural Language Processing (NLP) analysis using the NLTK library in Python. The goal is to extract meaningful information from unstructured text data and compare multiple documents based on linguistic patterns.

# Objectives
- Perform text preprocessing on raw documents
- Identify common word patterns and themes
- Extract named entities (people, places, organizations)
- Analyze word combinations using n-grams
- Compare texts for similarity and authorship clues

# Features & Methods
1. Preprocessing
Text is cleaned using:
- Tokenization (word splitting)
- Stop word removal
- Stemming and lemmatization
- Punctuation removal
2. Frequency Analysis
- Identifies the top 20 most common tokens in each text
- Helps determine key themes in each document
3. Named Entity Recognition (NER)
- Extracts entities such as:
- People
- Locations
- Organizations
- Used to help understand subject matter
4. N-gram Analysis
- Uses trigrams (3-word sequences)
- Finds most common phrase patterns
- Helps compare writing style across texts
5. Text Comparison
- Compares token overlap between documents
- Helps detect similarity and possible authorship relationships

# Output
The program outputs:
- Most frequent words
- Most common trigrams
- Named entities per text
- Comparison results between documents

# Limitations
- NER may misidentify some entities
- Stemming can distort word meaning
- Results depend on text size and quality
- Small datasets reduce accuracy of comparisons

# Tools Used
- Python
- NLTK (Natural Language Toolkit)
