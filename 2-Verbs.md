### Tenses
See the chapter [Tenses](https://github.com/krlx/simpleNLGgerman/wiki/7-Setting-the-tense) of this Wiki on how to change the tense of your verb/sentence.

### Passive
To realise a sentence with Stative Passive (Zustandspassiv), e.g. "Das Fahrrad ist abgeschlossen.", set     	`verb.setFeature(Feature.PASSIVE, true);`. To realise a sentence with Agentive Passive (Vorgangspassiv, e.g. "Das Fahrrad wird abgeschlossen.", set additionally `verb.setFeature(Feature.PROGRESSIVE, true);`.

You can either apply `setFeature(Feature.PASSIVE, true);` to the whole sentence or to the VerbPhrase only, which will result in different word order:

Passive is available in present and preterite tense.

### Reflexive Verbs
If you want a verb to be reflexive, add the reflexive pronoun before the verb in the VerbPhrase:
	`VPPhraseSpec verb = nlgFactory.createVerbPhrase("sich entwickeln");`


### Modal Verbs
Add second verb as postModifier, e.g. "sollen" as verb, "kommen" as postModifier. Modal verbs are currently only available in present tense.