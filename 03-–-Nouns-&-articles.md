Articles must be specified inside a NPPhraseSpec, in order to de inflected correctly. Examples:

`NPPhraseSpec subject = nlgFactory.createNounPhrase("das haus");`

`NPPhraseSpec subject = nlgFactory.createNounPhrase("ein haus");`

### Proper nouns
For all proper nouns, as for example company names, please set the corresponding feature to the `NounPhrase`:
`setFeature(LexicalFeature.PROPER, true)`

Then, the proper noun won't be inflected.
