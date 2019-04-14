## Phrases joined by a conjunction 

Like in SimpleNLG English, several options of creating a more complex sentence containing more than one clause exist. You can either create a so-called `CoordinatedPhraseElement`, as below, or simply add one sentence as a complement to another sentence.

        SPhraseSpec s1 = nlgFactory.createClause("meine Katze", "mögen", "Fisch");
        SPhraseSpec s2 = nlgFactory.createClause("mein Hund", "mögen", "Knochen");
        SPhraseSpec s3 = nlgFactory.createClause("mein Pferd", "mögen", "Gras");

        CoordinatedPhraseElement c = nlgFactory.createCoordinatedPhrase();
        c.addCoordinate(s1);
        c.addCoordinate(s2);
        c.addCoordinate(s3);

        String output = realiser.realiseSentence(c);
        System.out.println(output);

Per default, elements of the `CoordinatedPhraseElement` are separated by comma, and the last element is separated by "und".

        Meine Katze mag Fisch, mein Hund mag Knochen und mein Pferd mag Gras.

If you want to use another conjunction than "und", for instance "oder", you can specify this with:

        c.setConjunction("oder");

## Subordinate clauses 

Subordinate clauses can be added to the main clause using the addComplement method, where the kind of complementiser ("da", "weil", "und" etc.) to be used is set using the `setFeature` method.

        SPhraseSpec p = nlgFactory.createClause("die Sonne", "schneinen");
        SPhraseSpec q = nlgFactory.createClause("es", "regnen");
        
        q.setFeature(Feature.COMPLEMENTISER, "während");
        p.addComplement(q);
                
        String output = realiser.realiseSentence(p);
        System.out.println(output);
The output is:

        Die Sonne schneint, während es regnet.

By default, a clause set as a complement to another clause is added with a preceding comma. The comma is kept when a complementiser requiring a preceding comma is set, for instance "während". If "und" is set as complementiser, the comma is removed:

        SPhraseSpec p = nlgFactory.createClause("die Hund", "bellen");
        SPhraseSpec q = nlgFactory.createClause("die Katze", "miauen");
        
        q.setFeature(Feature.COMPLEMENTISER, "und");
        p.addComplement(q);
                
        String output = realiser.realiseSentence(p);
        System.out.println(output);

The output here is:

        Der Hund bellt und die Katze miaut.

Without

        q.setFeature(Feature.COMPLEMENTISER, "und");

it would be:

        Der Hund bellt, die Katze miaut.