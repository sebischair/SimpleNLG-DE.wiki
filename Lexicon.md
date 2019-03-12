SimpleNLG German contains a large default lexicon parsed from the German Wiktionary, which contains around 100.000 German verbs, nouns, adjectives and adverbs, including irregular inflected forms.
If you want, you can additionally add your own lexicon containing domain-specific terms. You can add it to SimpleNLG in the following way:

        Lexicon lexicon;
        NLGFactory nlgFactory;
        Realiser realiser;

        // Default lexicon provided by SimpleNLG
        Lexicon lexicon1 = Lexicon.getDefaultLexicon();
        // Your additional lexicon - adapt the path
        Lexicon lexicon2 = new XMLLexicon("./src/main/java/simplenlgger/lexicon/additional_lexicon.xml");
        
        this.lexicon = new MultipleLexicon(lexicon1, lexicon2);
        nlgFactory = new NLGFactory(lexicon);
        realiser = new Realiser(lexicon);

Below, you can see how SimpleNLG's default lexicon is structured. If you want to add a lexicon with your own words, please use the same XML-tags for your lexicon to work properly. You do not have to specify all tags given in the example, just if you add them, name them consistent to the default lexicon.