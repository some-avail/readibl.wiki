The reformatting is done by taking the text and surrounding words or word-parts with html-markup-styling. For example, prepositions like the word "into" take on a green color:  
`<span style=color:limegreen> into </span>`

In the definition-file "english.dat" (or genericly "language.dat") are categories (below in capitals) of words/strings listed that will get each their own style. Below are listed per category:
* categorial headers
* one sample string to be styled (a line in the definition-file)
* the html-styling code (the word "line" designates the stylable string)
* an explanation of the formatting string
  
PUNCTUATION OF SENTENCES TO HANDLE  
.  
Styling code: `line & "<br>&nbsp;&nbsp;&nbsp;&nbsp;"`  
Explanation:    After the dot a line-break is placed and then on the following line 4 non-breaking-spaces are placed so that an indent is created for each new line.  
  
PUNCTUATION OF SENTENCE-PARTS TO HANDLE  
,  
Styling code: `line & "<br>"`  
Explanation: After the comma only a line-break is placed so that each subsentence / clause gets a new line.
  
PRONOUNS TO HANDLE  
 that  
Styling code: `"<br>" & line`  
Explanation: A line-break is placed BEFORE the word "that" so that a subsentence is created on the following line starting with "that".

VERBS TO HANDLE  
 be  
Styling code: `"<span style=color:magenta>" & line & "</span>"`  
Explanation: the verb (or verb-part) is colored magenta; a pinkish color that is pretty strong highlighting because are so important in a sentence.  




        "SIGNAL-WORDS TO HANDLE",
        "LINK-WORDS TO HANDLE",
        "PREPOSITIONS TO HANDLE",
        "NOUN-ANNOUNCERS TO HANDLE",
        "NOUN-REPLACERS TO HANDLE",
        "AMBIGUOUS WORD-FUNCTIONS TO HANDLE"]






In the language.dat file one word per line is 

I will list them with the matching style:

PUNCTUATION OF SENTENCES TO HANDLE
After these word

