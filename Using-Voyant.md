In order to split tweets into single strings for analysis, we recommend using Voyant. We recommend this tool because it not only quickly splits the text, but also provides exportable CSV with the split strings, and counts. These can be useful in identifying high frequency words in your corpus, which is enormously valuable when working to add to the Word Bank or to create new REGEX functions for the transformer component of the tool. 

## Using Voyant

If you're unfamiliar with it, Voyant is am open-source, browser-based tool for text analysis. We encourage you to review some of [Voyant's documentation](https://voyant-tools.org/docs/#!/guide/about) prior to using it, or you can watch some tutorials on YouTube, such as [this one by Tom Liam Lynch](https://www.youtube.com/watch?v=LWyMU0fWX58) or [this one by Adventuruous Mind](https://www.youtube.com/watch?v=Aw06Ymx6joc).

The first step is to put your corpus into Voyant. Go to the [Voyant interface](https://voyant-tools.org/). You can upload a text file or files, paste a text, or paste a URL into the interface. Press the "reveal" button. Let Voyant do its magic. 

You should arrive at an interface with lots and lots of options. 

The next step is for you to click on the "Terms" button in the upper-left hand corner. See the screenshot below if you're having trouble finding this button. Also, play around with Voyant while you're here; you might discover some curious detail that others find useful!

![Screenshot of Voyant interface with an oval around and arrows pointing toward the "term" button](https://github.com/irsaal/urdu/blob/main/voyant_terms_button.png)


Click on the button for exporting data, which is a little square with an upward-right-pointing arrow with the text "export a URL, an embeddable tool, data, or a bibliographic reference." See the below screenshot for reference, since this one is tricky to find:

![Screenshot of Voyant interface with an oval around and arrows pointing to the "export data" button](https://github.com/irsaal/urdu/blob/main/voyant_export_data_button.png)


You should encounter a pop-up entitled "Export." Click on the downward caret entitled "Export Current Data." Four options should pop up. Select the bottom-most, "export all available data as tab separated values (text)." This will ensure you get all of the strings in your corpus. Consult the screenshot below as you'd like.

![Screenshot of Voyant pop-up for exporting current data](https://github.com/irsaal/urdu/blob/main/voyant_export_data.png)

And you should now have a TSV with all of the unique strings in your corpus! 



