### Separable Verbs

### Tenses
You can set the berbs in the following tense:

`sentence.setFeature(Feature.TENSE, Tense.PAST);`


### Passive
You can either apply `setFeature(Feature.PASSIVE, true);` to the whole sentence or to the VerbPhrase only, which will result in different word order:

    	SPhraseSpec sentence = nlgFactory.createClause();
    	NPPhraseSpec subject = nlgFactory.createNounPhrase("das fahrrad");
    	sentence.setSubject(subject);
    	VPPhraseSpec verb = nlgFactory.createVerbPhrase("abschließen");
    	**_verb_.setFeature(Feature.PASSIVE, true);**
    	sentence.setVerb(verb);
    	String output = realiser.realiseSentence(sentence);

Results in: "Das Fahrrad ist abgeschlossen."

But,