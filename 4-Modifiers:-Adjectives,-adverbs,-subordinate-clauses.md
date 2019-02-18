SimpleNLG German, just like SimpleNLG English, distinguishes between three types of modifiers: front modifiers (which go at the beginning of a phrase), pre-modifiers (which go immediately before the main noun or verb in a phrase), and post-modifiers (which go at the end of a phrase). 
Additionally to the English version, in SimpleNLG German you have a fourth type of modifier, which is simply called "modifier". When added, it always goes between the specifier and it's noun, as needed for example in "Der große Hund" ("groß" would be the modifier).
You can directly specify where a modifier goes by using:
* `addFrontModifier()`,
* `addPremodifier()`,
* `addPostmodifier()` or
* `addModifier()`.

Modifiers can be specified for all types of phrases.

If you add a modifier to a verb and the verb is separable (e.g. "abschließen" -> "schließt ab"), the modifier will be added in between the separable verb parts (e.g. "schließt schnell ab"). If you want to make sure that the text you want to add will be placed directly after the verb, even if the verb is separable, you should consider adding the text as a [Complement](https://github.com/krlx/simpleNLGgerman/wiki/5-Complements) instead.
Also, whereas Complements will be added directly after a verb, postModifiers will, if necessay, added after the verb and subject, e.g. in "Morgen laufen wir schnell nach Hause" ("schnell" would be postModifier), but "Es bleibt nur die Frage" ("nur" would be a Complement to the Verb). 

You can add adjectives and adverbs as modifiers, but also other clause components which should be added as static text, like `"Auf regionaler Ebene"`. (You could also add `"Auf regionaler Ebene"` as prepositional phrase instead of static text, then, the adjective would be conjugated etc.)

If you add or set a frontModifier to a whole sentence (SPhraseSpec), the word order will change and the verb will be placed after the modifier. The resulting output would be:

`Heute expandieren wir.`

This is not the case if you set a preModifier, which will leave the word order as it is.

### Adverbs
If you add a preModifier to an Adjective, SimpleNLG German will assume that adverbial usage is meant. For example, instead of making `das relative hohe Haus`, it will then put `das relativ hohe Haus`.

Adverb as Complement, as PostModifier wrongly positioned?
Daß Perot leitet können ein Unternehmen erfolgreich davon sind selbst seine Kritiker überzeugt. (selbst = Adverb)


### Predicative vs. attributive usage of adjectives
If you set an adjective as a modifier to a noun, attributive usage will be assumed and the adjective will be inflected. If you add an adjective as a postModifier to a verb, SimpleNLG will assume adverbial usage and not inflect the adjective. Example: "Das große Haus" (modifier to noun) vs. "Das Haus ist groß." (postModifier to verb).
If you need predicative usage with a noun (e.g. "Er liegt gut im Rennen"), set "gut" as a preModifier to the noun instead of as a modifier.