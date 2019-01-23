As in German, words are inflected differently according to their grammatical case, it can be set by the user.


* Genitive: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.GENITIVE);`` to a ``NounPhrase``
* Dative: For Dative, you have 2 options:
    * either, you set the ``NounPhrase`` which should be in dative as an indirect object to the whole sentence: ``sentence4.setIndirectObject(myNounPhrase);``
    * or, you set, analogeously to genitive, dative as a feature to a ``NounPhrase``: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.INDIRECT_OBJECT);``

* Akkusative: The same 2 options as for dative are also given for Genitive. 