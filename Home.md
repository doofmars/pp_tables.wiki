## data-service.php

The data-service supports the following get-calls:

* `data-service.php` Output without the HTML-ELEMENT-Reviewed
* `data-service.php?getReviewed` Full Output
* `data-service.php?game=X` Filter for entries with game type X
* `data-service.php?tag=X` Filter for entries with tag X, only one tag allowed! (Notice: 'Short' will also find tags like 'Very Short')

Combinations are possible:

* `data-service.php?getReviewed&game=X` 
Filter for entries with game type X and with the HTML-ELEMENT-Reviewed

### Full Output
```JSON
{ "data" : [
  [
    "<a href=\"URL\">Name<\/a>",
    "HTML-ELEMENT-getReviewed",
    "DATRE-STRING-Posted [d M Y]",
    "DATRE-STRING-Released [d M Y]",
    Downloads,
    Recs,
    "HTML-ELEMENT-AvRec",
    "HTML-ELEMENT-PhillipSays",
    FileSizeT,
    "HTML-ELEMENT-Playtime",
    "Game",
    "Type",
    "HTML-ELEMENT-Tags"
  ], [...]
}
```