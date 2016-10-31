
## Prerequisites
- Corpus for Training Data
- Correctional Corpus (optional)
- Text Pairs for Alignment
- Preprocessing for Corpus and Text Pair

### Corpus for Training Data
Corpus to be used for training data must be a pair of monolingual text that is line separated and has each line aligned between the source and target languages. Each line alignment should be the smallest segment of text that can be aligned with confidence. For example, sentences or even clauses of a sentence when sentences are long. Paragraphs are too lengthy and not as useful. Note that additional corpus can be added at any point without retraining entire dataset, it can append without any difference to training with all data from the start.

### Correctional Corpus (optional)
Correctional Corpus to be used for overriding statistical alignment derived from Corpus for Training Data. It currently is formatted to be a pair of monolingual text that is line separated. Each line must be aligned between the source and the target languages at word/phrase/ngram level. This is nearly identical to the Corpus for Training Data, except that instead of sentences that get ngrammed, these are already broken down to the smallest alignable segments and will not be ngrammed, each line pair are valid alignment entries. Note that even if the number of tokens in an alignment pair is longer than the number of ngrams used in the aligner config, it is still valid and will apply.

### Text Pairs for Alignment
Text Pairs for Alignment should be similar to in many ways to the aligned text used as Training Data. In fact it can be the same data and align the words in the corpus itself.

### Preprocessing
Before alignment can be done, preprocessing such as normalization, segmentation, tokenization, and sanitization.

Most common examples of preprocessing:
- Normalization
- Sanitization
- Segmentation
- Tokenization