As in German, words are inflected differently according to their grammatical case, it can be set by the user.

* **Nominative**: Default case
* **Genitive**: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.GENITIVE);`` to a ``NounPhrase``

* **Dative**: For dative, you have 2 options:
    * Either, you set the ``NounPhrase`` which should be in dative as an indirect object to the whole sentence: ``sentence4.setIndirectObject(myNounPhrase);``
    * Or, you set, analogeously to genitive, dative as a feature to a ``NounPhrase``: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.INDIRECT_OBJECT);``

* **Akkusative**: The same 2 options as for dative are also given for genitive:
    * Either, you set the ``NounPhrase`` which should be in akkusative as an direct object to the whole sentence: ``sentence4.setObject(myNounPhrase);``
    * Or, you set, analogeously to genitive, akkusative as a feature to a ``NounPhrase``: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.OBJECT);``