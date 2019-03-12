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

        <?xml version='1.0' encoding='UTF-8'?>
        <lexicon>
          <word>
            <base>Besitz</base>
            <id>2</id>
            <category>noun</category>
            <plural>Besitze</plural>
            <genus>m</genus>
            <genitive_sin>Besitzes</genitive_sin>
            <genitive_pl>Besitze</genitive_pl>
            <dative_sin>Besitz</dative_sin>
            <dative_pl>Besitzen</dative_pl>
            <akkusative_sin>Besitz</akkusative_sin>
            <akkusative_pl>Besitze</akkusative_pl>
          </word>
  <word>
    <base>widerspiegeln</base>
    <id>6</id>
    <regular>True</regular>
    <separable>True</separable>
    <reflexive>True</reflexive>
    <part1>wider</part1>
    <preterite>spiegelte wider</preterite>
    <participle2>widergespiegelt</participle2>
    <firstPerPres>spiegele wider</firstPerPres>
    <secPerPres>spiegelst wider</secPerPres>
    <thirdPerPres>spiegelt wider</thirdPerPres>
    <category>verb</category>
  </word>
  <word>
    <base>klieben</base>
    <id>7</id>
    <preterite></preterite>
    <participle2></participle2>
    <firstPerPres>kliebe</firstPerPres>
    <secPerPres>kliebst</secPerPres>
    <thirdPerPres>kliebt</thirdPerPres>
    <category>verb</category>
  </word>
  <word>
    <base>heißen</base>
    <id>8</id>
    <regular>False</regular>
    <separable>False</separable>
    <reflexive>False</reflexive>
  </word>
  <word>
    <base>Bereich</base>
    <id>9</id>
    <category>noun</category>
    <plural>Bereiche</plural>
    <genus>m</genus>
    <genitive_pl>Bereiche</genitive_pl>
    <dative_pl>Bereichen</dative_pl>
    <akkusative_pl>Bereiche</akkusative_pl>
  </word>
  <word>
    <base>baden</base>
    <id>10</id>
    <regular>True</regular>
    <separable>False</separable>
    <reflexive>False</reflexive>
    <preterite>badete</preterite>
    <participle2>gebadet</participle2>
    <firstPerPres>bade</firstPerPres>
    <secPerPres>badest</secPerPres>
    <thirdPerPres>badet</thirdPerPres>
    <category>verb</category>
  </word>
  <word>
    <base>Fonds</base>
    <id>11</id>
    <category>noun</category>
    <plural>Fonds</plural>
    <genus>m</genus>
    <genitive_sin>Fonds</genitive_sin>
    <genitive_pl>Fonds</genitive_pl>
    <dative_sin>Fonds</dative_sin>
    <dative_pl>Fonds</dative_pl>
    <akkusative_sin>Fonds</akkusative_sin>
    <akkusative_pl>Fonds</akkusative_pl>
  </word>
  <word>
    <base>Russische Föderation</base>
    <id>12</id>
    <category>noun</category>
    <genus>f</genus>
    <dative_sin>—</dative_sin>
  </word>
  <word>
    <base>Vereinigte Arabische Emirate</base>
    <id>13</id>
    <category>noun</category>
    <genus>f</genus>
    <dative_sin>—</dative_sin>
  </word>
  <word>
    <base>ausgeprägt</base>
    <id>14</id>
    <category>adjective</category>
    <comp>ausgeprägter</comp>
    <sup>ausgeprägtesten</sup>
  </word>
</lexicon>


