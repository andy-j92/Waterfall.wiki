# UML Diagram
![](https://github.com/andy-j92/Waterfall/blob/master/Documents/UML_CVAnalyzer.png)

CV Analyzer uses libraries to provide the features.
* Pyteaser to summarize texts. Also to summarize based on the given keywords.
* Textrazor to extract keywords from the texts.
* Other libraries to extract texts from file(s).

Also, the server exposes a set of APIs to the client side. See [**Project APIs**](https://github.com/andy-j92/Waterfall/wiki/Project-APIs) for more details.


# UML Sequence Diagrams
## UML Sequence Diagram for summarizing (Normal) texts.
![](https://github.com/andy-j92/Waterfall/blob/master/Documents/UML_Sequence_Summary.png)

1. User uploads file(s).
2. Submit button uploads the file(s) to the server to extract texts.
3. The texts are stored in the session storage for performance.
3. Summarize button makes a request to the server to summarize the text.
4. The summaries are displayed on the UI,

## UML Sequence Diagram for extracting keywords.
![](https://github.com/andy-j92/Waterfall/blob/master/Documents/UML_Sequence_Keywords.png)
1. User uploads file(s).
2. Submit button uploads the file(s) to the server to extract the texts.
3. The texts are stored in the session storage for performance.
4. Extract button makes a request to the server to extract keywords.
5. The keywords are also stored in the session storage.
6. The keywords are displayed on the UI

## UML Sequence Diagram for summarizing (Based on the given keywords) texts.
![](https://github.com/andy-j92/Waterfall/blob/master/Documents/UML_Sequence_summary_keyword.png)
1. Given that the user has uploaded file(s) to the server and got the texts.
2. Keyword search feature summarizes the texts based on the given keywords by clicking on the keywords extracted or entering in the keywords.
3. The summaries (based on the keywords) are displayed on the UI
