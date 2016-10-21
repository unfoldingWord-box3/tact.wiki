
# Overview

- Steps
- Prerequisites
- Training Data as corpus for Alignment requires preprocessing.

## Steps
### Creating new Aligner
1. Preprocess corpus for training data
1. Create phrase table with corpus as training data
1. Save phrase table for usage in aligner

### Using the Aligner
1. Preprocess text pairs for alignment
1. Provide phrase table to aligner
1. Align text pairs

### Appending to existing Aligner
1. Start with previous phrase table
1. Preprocess new corpus
1. Append phrase table with new corpus


## Prerequisites
- Corpus for Training Data
- Text Pairs for Alignment
- Preprocessing for Corpus and Text Pair

### Corpus for Training Data
Corpus to be used for training data must be a pair of monolingual text that is line separated and has each line aligned between the source and target languages. Each line alignment should be the smallest segment of text that can be aligned with confidence. For example, sentences or even clauses of a sentence when sentences are long. Paragraphs are too lengthy and not as useful.

### Text Pairs for Alignment
Text Pairs for Alignment should be similar to in many ways to the aligned text used as Training Data. In fact it can be the same data and align the words in the corpus itself.

### Preprocessing
Before alignment can be done, preprocessing such as normalization, segmentation, tokenization, and sanitization.

Most common examples of preprocessing:
- Normalization
- Sanitization
- Segmentation
- Tokenization

#### Normalization
Before most tasks can be performed reliably and consistently, text must be normalized. This ensures that the system understands the characters and doesn't treat multiple encodings of the same character differently. Ensure all text is encoded with the same encoding UTF8 and with certain languages benefit from composition or decomposition.

#### Sanitization
Quality over quantity. It is better to have less high quality data, then lots of low quality data. "When in doubt, throw it out."

Sanitization is cleaning the corpus by removing problems from lines that are salvage-able and remove lines that may cause more harm than good. Remove line pairs and not just a line from one language.

Most common examples:
- Wrong language in text
- Vastly different line lengths between line pair
- High ratio of punctuation or special characters
- Markup or formatting like html, json, etc...

#### Segmentation
Segmentation is the process of taking a string and finding smaller contexts. Examples include parsing sentences from a paragraph and clauses from a sentence. Segmentation must produce the same number of segments from the source and target. If the segment counts do not match, the segmentation does not provide value and hurt the remaining data set. Segmentation is typically language specific to be accurate. Many languages in the same family are similar but commonly misleading.

#### Tokenization
Tokenization is the process of parsing tokens, such as words and punctuation, from a segment string. Much like segmentation tokenization is typically language specific to be highly accurate. Many languages in the same family are the same. Most differences are between languages families and character range usage.
