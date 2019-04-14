An `SPhraseSpec` can have multiple subjects, objects and complements but not multiple verbs (although a future version of SimpleNLG might include this functionality). This is done with `CoordinatedPhraseElement`:

        SPhraseSpec sentence = nlgFactory.createClause();

        NPPhraseSpec subject1 = nlgFactory.createNounPhrase("Mary");
        NPPhraseSpec subject2 = nlgFactory.createNounPhrase("der Hund");

        CoordinatedPhraseElement c = nlgFactory.createCoordinatedPhrase();
        c.addCoordinate(subject1);
        c.addCoordinate(subject2);

        VPPhraseSpec verb = nlgFactory.createVerbPhrase("laufen");

        sentence.setSubject(c);
        sentence.setVerb(verb);

        String output = realiser.realiseSentence(sentence);
        System.out.println(output);
