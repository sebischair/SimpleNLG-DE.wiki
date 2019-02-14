As in German, words are inflected differently according to their grammatical case, it can be set by the user.

* **Nominative**: Default case
* **Genitive**: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.GENITIVE);`` to a ``NounPhrase``

* **Dative**: For dative, you have 2 options:
    * Either, you set the ``NounPhrase`` which should be in dative as an indirect object to the whole sentence: ``sentence4.setIndirectObject(myNounPhrase);``
    * Or, you set, analogeously to genitive, dative as a feature to a ``NounPhrase``: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.INDIRECT_OBJECT);``

* **Akkusative**: The same 2 options as for dative are also given for genitive:
    * Either, you set the ``NounPhrase`` which should be in akkusative as an direct object to the whole sentence: ``sentence4.setObject(myNounPhrase);``
    * Or, you set, analogeously to genitive, akkusative as a feature to a ``NounPhrase``: ``myNounPhrase.setFeature(InternalFeature.CASE, DiscourseFunction.OBJECT);``


Different oder of dative- and accusative obejcts: Generally, the dative obejct is placed before the accusative object, and thus in SimpleNLG German, it is implemented like this as well. Even though, there are cases when the accusative object. has to be set before the dative object (http://www.canoo.net/services/OnlineGrammar/Satz/Wortstellung/Stellungsfeld/Mittelfeld/Objekt.html). This is currently not covered by SimpleNLG German. Nevertheless, sentences with such structure can be realised with a workaround. If an accusative before the dative object is needed, "INDIRECT\_OBJECT" can be set as a "CASE" feature to the dative object, and after that, the dative object can be set as a postModifier to the accusative object