# Usage

## Launching the software

### Windows & OSX
Double-click on TopicModelingTool-FR.jar in the target folder

### Linux
Using the command line, navigate to the target folder and ```java -jar TopicModelingTool-FR.jar```



## Actually using the software

![](https://i.imgur.com/mlKBOOh.png)

1. Single click on ```Select Input File or Dir``` and navigate to your dataset

2. Single click on ```Select Output File``` and choose where you want to store the results

3. Adjust the number of topics and modify the RegEx for tokenisation. The one by default does tokenise languages with diacritics and accents. More info on how to create a RegEx [here](https://regex101.com/).

4. Single click on ```Advanced...``` to adjust the different options: 
  *  ```Stopword file``` is a one-word-per-line text file containing stop words, i.e. tokens/words that should not be taken into account because they create noise (typical examples include *he*, *she*, *it*, *is*, etc.). The MALLET English stopword file is used by default, you **must** use a different one if you work with another language. 

  * Unchecking ```Case sensitive``` allows you to transform all uppercase letters to their lowercase equivalent, thus taking into account the fact that some words start sentences.

  * ```Number of iterations``` is the number of times LDA will iterate through the data

  * ```Number of words printed``` is the number of tokens that will be returned to define a single topic

5. ```Number of topics``` is the number of topics you wish to retrieve from your dataset.

6. Clicking on ```Train topics``` will first import the data and then launch LDA, displaying the process in the ```Console``` -- which will also tell you when the process is completed and when the output files have been generated.