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

# Diskussion
In der Vorlagen der Veröffentlichungsformulare für OPUS 4.8.1 sind in der Regel die Felder CompletedDate ("Datum der Veröffentlichung (online)"), CompletedYear ("Jahr der Fertigstellung") und PublishedDate ("Datum der Erstveröffentlichung") vorhanden. CompletedDate ist ein Pflichtfeld und wird mit dem aktuellen Datum vorbelegt. Die anderen beiden Felder können optional ausgefüllt werden. 

CompletedDate kann als Fallback-Feld betrachtet werden, da es bei Beibehaltung dieser Vorgaben immer belegt sein müsste. D.h. es würde als letztes (bzw. vorletztes, sofern man noch ServerDatePublished als letzten Fallback nimmt) ausgewertet werden. 

PublishedYear wird in den Veröffentlichungsformularen nicht abgefragt. D.h. eine Fachkraft würde diese Angabe ganz bewusst im Admin-Bereich tätigen.

Wenn man PublishedDate und PublishedYear als Referenz bei Zweitveröffentlichungen auf den Erscheinungszeitpunkt der Erstveröffentlichung begreift, wären für das vorliegende Werk vorrangig die Felder CompletedYear und CompletedDate auszuwerten.

Dann sollten die Felder in der Reihenfolge CompletedYear CompletedDate PublishedYear PublishedDate ausgewertet werden.

Ansonsten wären die den Veröffentlichungsformularen entsprechenden Auswertungsreihenfolgen entweder PublishedYear CompletedYear PublishedDate CompletedDate oder PublishedYear PublishedDate CompletedYear CompletedDate.

Ggf. kann jeweils ServerDatePublished als Fallback verwendet werden.

