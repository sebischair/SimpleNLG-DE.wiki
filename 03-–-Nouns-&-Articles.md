### Articles
Articles must be specified inside a NPPhraseSpec or as a determiner, in order to de inflected correctly. Examples:

`NPPhraseSpec subject1 = nlgFactory.createNounPhrase("das haus");`

`NPPhraseSpec subject2 = nlgFactory.createNounPhrase("ein haus");`

`NPPhraseSpec subject3 = nlgFactory.createNounPhrase("haus");`

`subject3.setDeterminer("der");

### Plural
For setting a noun to plural, you have 2 options. Either set

`setFeature(NumberAgreement.PLURAL, true)`

or set

`setPlural(true);`

to the noun.

### Proper nouns
For all proper nouns, as for example company names, please set the corresponding feature to the `NounPhrase`:

`setFeature(LexicalFeature.PROPER, true)`

Then, the proper noun won't be inflected.