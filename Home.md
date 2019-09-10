# **Similaritipsum**

Similaritipsum is a small application for checking the similarity between words converted to symbols.
Each letter in a word is converted depending on their type.
Vowles is converted to the '%', consonants are converted to the '*', empty spaces to the '>' and other characters to the '<'. After the word is converted it will be compared to a different word and result will be a percentage of their similarity. The difference is measured using leven library (https://github.com/sindresorhus/leven). For the testing purposes, I took bunch of words from once of lorem ispsum sites using GET request and I have compared each word with others.
