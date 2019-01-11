### Separable Verbs

### Tenses
You can set the berbs in the following tense:

`sentence.setFeature(Feature.TENSE, Tense.PAST);`


### Passive
To realise a sentence with "Zustandspassiv" ("Das Fahrrad ist abgeschlossen."), set     	`verb.setFeature(Feature.PASSIVE, true);`. To realise a sentence with "Vorgangspassiv" ("Das Fahrrad wird abgeschlossen."), set additionally `verb.setFeature(Feature.PROGRESSIVE, true);`. T

You can either apply `setFeature(Feature.PASSIVE, true);` to the whole sentence or to the VerbPhrase only, which will result in different word order: