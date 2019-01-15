SimpleNLG German, just like SimpleNLG English, distinguishes between three types of modifiers: front modifiers (which go at the beginning of a phrase), pre-modifiers (which go immediately before the main noun or verb in a phrase), and post-modifiers (which go at the end of a phrase). You can directly specify where a modifier goes by using `addFrontModifier()`, `addPremodifier()`, or `addPostmodifier()`. If you use the more general `addModifier()`, then SimpleNLG will decide where to place your modifier. Modifiers can be specified for all types of phrases.

If you add a modifier to a verb and the verb is separable (e.g. "abschließen" -> "schließt ab"), the modifier will be added in between the separable verb parts (e.g. "schließt schnell ab").

You can add adjectives and adverbs as modifiers, but also other clause components which should be added as static text, like `"Auf regionaler Ebene"`. (You could also add `"Auf regionaler Ebene"` as prepositional phrase instead of static text, then, the adjective would be conjugated etc.)

_**Prepositions should be added as a complement to the noun and not as a modifier (see Issue #90 why - to be solved)**_

If you add or set a frontModifier to a whole sentence (SPhraseSpec), the word order will change and the verb will be placed after the modifier. The resulting output would be:

`Heute expandieren wir.`

This is not the case if you set a preModifier, which will leave the word order as it is.

Full example:
```
SPhraseSpec sentence = nlgFactory.createClause();
NPPhraseSpec subject = nlgFactory.createNounPhrase("wir");
VPPhraseSpec verb = nlgFactory.createVerbPhrase("expandieren");
sentence.setFrontModifier("heute");
sentence.setSubject(subject);
sentence.setVerb(verb);
String output = realiser.realiseSentence(sentence);
System.out.println(output);
```

If you add an adjective to a noun via add/setPreModifier, the adjective will be placed before the noun, and between the article and noun, if specified:
`Der große Hund läuft.`