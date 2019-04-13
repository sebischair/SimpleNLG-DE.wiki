Prepositional phrases, like "im Park", work exactly the same as in SimpleNLG English. Two ways of constructing a prepositional phrase exist. Either, the prepositional phrase can be added as a whole, as a complement to the sentence:
```
sentence.addComplement("in dem Park");
```
Or, the elements of the phrase can be specified separately, and then the prepositional phrase added as a complement to the sentence:
```
NPPhraseSpec place = nlgFactory.createNounPhrase("park");
place.setDeterminer("der");
PPPhraseSpec pp = nlgFactory.createPrepositionPhrase();
pp.addComplement(place);
pp.setPreposition("in");
sentence.addComplement(pp);
```