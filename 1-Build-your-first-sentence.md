SimpleNLG German lets you build sentences in the most similar way to [SimpleNLG English](https://github.com/simplenlg/simplenlg/wiki/Section-III-–-Getting-started) that was possible. However, German grammar is different to English grammar and sometimes more complex. Therefore, sometimes additional user input is possible and required for certain sentence forms. This is also explained throughout this tutorial.

This section will explain the simplest way of creating your first sentence. 

### Setup
First, you need to create a Java program which can call SimpleNLG's methods. To do so, add the SimpleNLG .jar file to the classpath of your new Java project. Create a new Java class containing a main method.

In this class, add the following import statements and create the most important modules needed for using SimpleNLG:
```
import main.java.simplenlgger.framework.*;
import main.java.simplenlgger.lexicon.Lexicon;
import main.java.simplenlgger.realiser.german.Realiser;
import main.java.simplenlgger.phrasespec.*;
import main.java.simplenlgger.features.*;

public class MyClass {
    public static void main(String[] args) {
        Lexicon lexicon = Lexicon.getDefaultLexicon();
        NLGFactory nlgFactory = new NLGFactory(lexicon);
        Realiser realiser = new Realiser(lexicon);
    }
}
```
Now, the setup is done and we can proceed with building the first sentence.

### Create a sentence