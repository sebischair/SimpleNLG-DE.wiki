## Phrases joined by a conjunction 

One way of generating a sentence with multiple clauses is to use the SimpleNLG class `CoordinatedPhraseElement`.

        SPhraseSpec s1 = nlgFactory.createClause("meine Katze", "mögen", "Fisch");
        SPhraseSpec s2 = nlgFactory.createClause("mein Hund", "mögen", "Knochen");
        SPhraseSpec s3 = nlgFactory.createClause("mein Pferd", "mögen", "Gras");

        CoordinatedPhraseElement c = nlgFactory.createCoordinatedPhrase();
        c.addCoordinate(s1);
        c.addCoordinate(s2);
        c.addCoordinate(s3);

The `CoordinatedPhraseElement c` object can then be realised as a sentence:

        String output = realiser.realiseSentence(c);
        System.out.println(output);

If you do not supply a conjunction using the method `setConjunction`, the conjunction ‘und’ will automatically be used because it is the default. In this case, the resulting sentence would be:

        Meine Katze mag Fisch, mein Hund mag Knochen und mein Pferd mag Gras.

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

By default, a clause set as a complement to another clause is added with a preceding comma. The comma is kept when a complementiser requiring a preceding comma is set, for instance "während" ("while"). If "und" ("and) is set as complementiser, the comma is removed. The ourput to:

        SPhraseSpec p = nlgFactory.createClause("die Hund", "bellen");
        SPhraseSpec q = nlgFactory.createClause("die Katze", "miauen");
        
        q.setFeature(Feature.COMPLEMENTISER, "und");
        p.addComplement(q);
                
        String output = realiser.realiseSentence(p);
        System.out.println(output);

is, for instance:
        Der Hund bellt und die Katze miaut.

Without

        q.setFeature(Feature.COMPLEMENTISER, "und");

it would be:

        Der Hund bellt, die Katze miaut.