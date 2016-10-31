## I. Creating/Training new Aligner
1. Preprocess corpus for training data, and optional correction corpus
1. Create phrase table with corpus as training data
1. Create correctional phrase table with correction corpus
1. Save phrase table for usage in aligner

## II. Using the Aligner
1. Preprocess text pairs for alignment
1. Provide phrase table to aligner
1. Align text pairs

## III. Appending to existing Aligner
1. Start with previous phrase table
1. Preprocess new corpus for training data and corrections
1. Append phrase table(s) with respective new corpus