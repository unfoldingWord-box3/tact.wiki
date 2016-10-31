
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