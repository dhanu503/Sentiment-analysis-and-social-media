Explains interpretability, no need for labeled data, and suitability for teaching and prototyping.
Text preprocessing
Tokenization (units for sentiment)
Stopword removal (reduce noise)
Lemmatization (normalize word forms for lexicon lookups)
VADER
Valence lexicon and rule-based combination
Rules for punctuation, capitalization, and negation
Compound score and mapping to positive/negative/neutral
TextBlob
Polarity vs subjectivity
Rule-based tagger + sentiment lexicon
Ensemble and confidence
Combining VADER and TextBlob
How the final label and confidence value are produced
The rest of the README (Features, Tech stack, Project structure, Setup, Running, Usage, API, Testing, License) is unchanged but comes after the theory section so the file is theory-first and still usable for setup and running on GitHub.
