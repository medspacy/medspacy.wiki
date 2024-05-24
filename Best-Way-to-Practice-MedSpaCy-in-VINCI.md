## Issues
*  MedSpaCy has case sensitive issue with context rule component.

## Suggestion
* Suggest changes to the window function and DocConsumer
* Update window function to take in a different number of tokens in each direction. Currently it takes (int, left=True, right=True), and it will get the same number of tokens in each direction. I would prefer if it took in (left=int, right=int).
* DocConsumer does not output sent.text and window().text. For my project, I created custom attributes "AnchoredSentence" and "Snippet" in order to output these to the database with the DocConsumer. Consider updating the code so this extra step is unnecessary. 


## Other Useful notebooks
1. load token tagger rules and build target rules based on token tagger rules: https://github.com/abchapman93/ReHouSED/blob/main/notebooks/01-Entity-Extraction.ipynb
2. pipeline: https://github.com/abchapman93/VA_COVID-19_NLP_BSV/blob/master/notebooks/01-target-matching.ipynb