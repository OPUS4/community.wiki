# Mapping der Datumsfelder

| Modul | Format | Datumsfelder OPUS 4.8.0.3 | Anmerkungen | Datumsfelder OPUS 4.8.1 |
|--------|--------|--------|--------|--------|
| citationExport | BibTeX | CompletedDate <br/> CompletedYear <br/> PublishedDate <br/> PublishedYear | | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear |
| | RIS | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear | | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear |
| export | BibTeX | CompletedYear | Andere Datumsfelder sind auskommentiert; eigentlich: <br/> PublishedYear <br/> CompletedDate <br/> PublishedYear <br/> CompletedYear | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear |
| | CSV | CompletedYear <br/> CompletedDate <br/> PublishedYear <br/> PublishedDate | In 4.8.1 wird zusätzlich published_year eingeführt; warum? -> bf | |
| | CSV-FN | - | neu mit 4.8.1 | CompletedYear <br/> CompletedDate <br/> PublishedYear <br/> PublishedDate |
| | publist | CompletedDate <br/> CompletedYear <br/> _bzw._ <br/> PublishedDate <br/> PublishedYear | | |
| | RIS | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear | Co<b><u>ml</u></b>etedDate ist falsch geschrieben; funktioniert daher nicht | CompletedDate <br/> PublishedDate <br/> CompletedYear <br/> PublishedYear |
| frontdoor | HTML Meta Tags | PublishedDate <br/> PublishedYear | | |
| oai | MARC | CompletedYear <br/> CompletedDate <br/> PublishedYear <br/> PublishedDate <br/> ServerDatePublished | | |
| | OAI-DC | PublishedDate <br/> CompletedDate <br/> PublishedYear <br/> CompletedYear <br/> ServerDatePublished | | |
| | XMDP | PublishedDate <br/> CompletedDate <br/> PublishedYear <br/> CompletedYear <br/> ServerDatePublished | | |
| framework / vendor | DataCite | ServerDatePublished | | |
