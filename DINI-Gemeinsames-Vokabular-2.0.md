# Mapping-Tabellen

* [Konkordanz Gemeinsames Vokabular > OPUS 4](#konkordanz-gemeinsames-vokabular--opus-4)
* [Mapping Exportformate GUI / intern (BibTeX, RIS, DataCite, HTML-Meta-Tags)](#mapping-exportformate-gui--intern)
* [Mapping OAI-PMH-Formate (Exportformate; MARCXML, OAI-DC für OpenAIRE)](#mapping-oai-pmh-formate-export)
* [Mapping Importformate (BibTeX, Crossref)](#mapping-importformate)


## Konkordanz Gemeinsames Vokabular > OPUS 4 

| Status DINI | DINI v1.0 | DINI v2.0 | Status OPUS | OPUS |
| --- | --- | --- | --- | --- |
| kapitalisiert | preprint | Preprint | vorh. | preprint |
| kapitalisiert | workingPaper | WorkingPaper | vorh. | workingpaper |
| kapitalisiert | article | Article | vorh. | article |
| neu |  | ResearchArticle | neu | researcharticle |
| neu |  | ReviewArticle | neu | reviewarticle  |
| neu |  | Corrigendum | neu | corrigendum |
| neu |  | DataPaper | neu | datapaper |
| neu |  | SoftwarePaper | neu | softwarepaper |
| neu |  | Editorial | neu | editorial |
| neu |  | LetterToTheEditor | neu | letter |
| kapitalisiert | contributionToPeriodical | ContributionToPeriodical | vorh. | contributiontoperiodical |
|  | PeriodicalPart | PeriodicalPart | vorh. | periodicalpart |
|  | Periodical | Periodical | vorh. | periodical |
| kapitalisiert | bookPart | BookPart | vorh. | bookpart |
| kapitalisiert | book | Book | vorh. |  book |
| neu |  | Monograph | neu | monograph |
| neu |  | EditedCollection | neu | editedcollection |
| neu |  | SourceEdition | neu | sourceedition  |
|  | Manuscript | Manuscript | - | -<sup>[1.1](#noopus)</sup> |
|  | StudyThesis | StudyThesis | vorh. | studythesis |
| kapitalisiert | bachelorThesis | BachelorThesis | vorh. | bachelorthesis |
| kapitalisiert | masterThesis | MasterThesis | vorh. | masterthesis |
| kapitalisiert | doctoralThesis | DoctoralThesis | - | -<sup>[1.1](#noopus)</sup> |
| neu |  | PhDThesis | vorh. | doctoralthesis |
| neu |  | Habilitation | vorh. | habilitation  |
| kapitalisiert | conferenceObject | ConferenceObject | vorh. | conferenceobject |
| neu |  | ConferenceProceedings | neu | conferenceproceedings |
| neu |  | ConferenceSlides | neu | conferenceslides |
| neu |  | ConferencePaper | neu | conferencepaper |
| neu |  | ConferencePoster | neu | conferenceposter |
| neu |  | MeetingAbstract | neu | conferenceabstract |
| kapitalisiert | lecture | Lecture | vorh. | lecture |
| geändert | review | Recension | vorh. | review |
| kapitalisiert | annotation | Annotation | vorh. | annotation |
| kapitalisiert | patent | Patent, Norm, Standard |  neu | patent |
| kapitalisiert | report | Report | vorh. | report |
|  | MusicalNotation | MusicalNotation | neu | musicalnotation |
|  | Sound | Sound | vorh. | sound |
|  | Image | Image | vorh. | image |
|  | MovingImage | MovingImage | vorh. | movingimage |
|  | StillImage | StillImage | - | -<sup>[1.1](#noopus)</sup> |
|  | CourseMaterial | CourseMaterial | vorh. | coursematerial |
|  | Website | Website | neu | website |
|  | Software | Software | neu | software |
| korrigiert | Cart**h**ographicMaterial | CartographicMaterial | - | -<sup>[1.1](#noopus)</sup> |
|  | ResearchData | ResearchData | neu | researchdata |
| neu |  | PartOfADynamicWebResource | neu | dynamicwebresourcepart |
| neu |  | DynamicWebResource | neu | dynamicwebresource |
|  | Other | Other | vorh. | other |

<a class="anchor" id="noopus">1.1</a> Der Dokumenttyp wird nicht in OPUS 4 aufgenommen


## Mapping Exportformate GUI / intern

| DINI v2.0 | OPUS | BibTeX<sup>[2.1](#record-and-list)</sup> | RIS<sup>[2.1](#record-and-list)</sup> | DataCite-XML<sup>[2.2](#datacite)</sup> | HTML-Meta-Tags<sup>[2.3](#metatags)</sup> | 
| --- | --- | --- | --- | --- | --- | 
| Preprint | preprint | unpublished | INPR |   | journal_paper |
| WorkingPaper | workingpaper | techreport | RPRT |   | working_paper |
| Article | article | article | JOUR |   | journal_paper |
| ResearchArticle | researcharticle | article | JOUR |   | journal_paper |
| ReviewArticle | reviewarticle  | article | JOUR |   | journal_paper |
| Corrigendum | corrigendum | article | JOUR |   | journal_paper |
| DataPaper | datapaper | article | JOUR |   | journal_paper |
| SoftwarePaper | softwarepaper | article | JOUR |   | journal_paper |
| Editorial | editorial | article | JOUR |   | journal_paper |
| LetterToTheEditor | letter | article | JOUR |   | journal_paper |
| ContributionToPeriodical | contributiontoperiodical | article | MGZN |   | journal_paper |
| PeriodicalPart | periodicalpart | article | JOUR |   | journal_paper |
| Periodical | periodical | article | JFULL |   | other |
| BookPart | bookpart | incollection | CHAP |   | book_part |
| Book |  book | book | BOOK |   | book |
| Monograph | monograph | book | BOOK |  | book |
| EditedCollection | editedcollection | book | EDBOOK |   | book |
| SourceEdition | sourceedition  | book | EDBOOK |   | book |
| StudyThesis | studythesis | misc | THES |   | thesis |
| BachelorThesis | bachelorthesis | mastersthesis | THES |   | thesis |
| MasterThesis | masterthesis | mastersthesis | THES |   | thesis |
| PhDThesis | doctoralthesis | phdthesis | THES |   | thesis |
| Habilitation | habilitation  | phdthesis | THES |   | thesis |
| ConferenceObject | conferenceobject | inproceedings | CPAPER |   | conference_paper |
| ConferenceProceedings | conferenceproceedings | proceedings | CONF |   | conference_paper |
| ConferenceSlides | conferenceslides | inproceedings | SLIDE |   | conference_paper |
| ConferencePaper | conferencepaper | inproceedings | CPAPER |   | conference_paper |
| ConferencePoster | conferenceposter | inproceedings | CPAPER |   | conference_paper |
| MeetingAbstract | conferenceabstract | inproceedings | ABST |   | conference_paper |
| Lecture | lecture | misc | GEN |   | other |
| Recension | review | misc | GEN |  | other |
| Annotation | annotation | misc | LEGAL |   | other |
| Patent, Norm, Standard | patent | misc | PAT |   | other |
| Report | report | techreport | RPRT |   | other |
| MusicalNotation | musicalnotation | misc | MUSIC |   | other |
| Sound | sound | misc | SOUND |   | other |
| Image | image | misc | ADVS |   | other |
| MovingImage | movingimage | misc | VIDEO |   | other |
| CourseMaterial | coursematerial | misc | GEN |   | other |
| Website | website | misc | WEB |   | other |
| Software | software | misc | COMP |   | other |
| ResearchData | researchdata | misc | GEN |   | other |
| PartOfADynamicWebResource | dynamicwebresourcepart | misc | BLOG |   | other |
| DynamicWebResource | dynamicwebresource | misc | BLOG |   | other |
| Other | other | misc | GEN |   | other |

<a class="anchor" id="record-and-list">2.1</a> Einzeltreffer- und Listenexport aus OPUS 4<br />
<a class="anchor" id="datacite">2.2</a> Format für die Registrierung von DOIs in DataCite Fabrica<br />
<a class="anchor" id="metatags">2.3</a> Meta-Tags im HTML-Quellcode der Frontdoor für die Indexierung durch Suchmaschinen


## Mapping OAI-PMH-Formate (Export)

| DINI v2.0 | OPUS | MARCXML | OpenAIRE v3 (OAI-DC) |
| --- | --- | --- | --- |
| Preprint | preprint |   | preprint |
| WorkingPaper | workingpaper |   | workingPaper |
| Article | article |   | article |
| ResearchArticle | researcharticle |   | article |
| ReviewArticle | reviewarticle  |   | article |
| Corrigendum | corrigendum |   | article |
| DataPaper | datapaper |   | article |
| SoftwarePaper | softwarepaper |   | article |
| Editorial | editorial |   | article |
| LetterToTheEditor | letter |   | article |
| ContributionToPeriodical | contributiontoperiodical |   | contributionToPeriodical |
| PeriodicalPart | periodicalpart |   | other<sup>[3.1](#other)</sup> |
| Periodical | periodical |   | other<sup>[3.1](#other)</sup> |
| BookPart | bookpart |   | bookPart |
| Book |  book |   | book |
| Monograph | monograph |   | book |
| EditedCollection | editedcollection |   | book |
| SourceEdition | sourceedition  |   | book |
| StudyThesis | studythesis |   | other<sup>[3.1](#other)</a></sup> |
| BachelorThesis | bachelorthesis |   | bachelorThesis |
| MasterThesis | masterthesis |   | masterThesis |
| PhDThesis | doctoralthesis |   | doctoralThesis |
| Habilitation | habilitation  |   | doctoralThesis |
| ConferenceObject | conferenceobject |   | conferenceObject |
| ConferenceProceedings | conferenceproceedings |   | conferenceObject |
| ConferenceSlides | conferenceslides |   | conferenceObject |
| ConferencePaper | conferencepaper |   | conferenceObject |
| ConferencePoster | conferenceposter |   | conferenceObject |
| MeetingAbstract | conferenceabstract |   | conferenceObject |
| Lecture | lecture |   | lecture |
| Recension | review |   | review |
| Annotation | annotation |   | annotation |
| Patent, Norm, Standard | patent |   | patent |
| Report | report |   | report |
| MusicalNotation | musicalnotation |   | other<sup>[3.1](#other)</sup> |
| Sound | sound |   | other |
| Image | image |   | other |
| MovingImage | movingimage |   | other |
| CourseMaterial | coursematerial |   | other<sup>[3.1](#other)</sup> |
| Website | website |   | other |
| Software | software |   | other |
| ResearchData | researchdata |   | other |
| PartOfADynamicWebResource | dynamicwebresourcepart |   | other |
| DynamicWebResource | dynamicwebresource |   | other |
| Other | other |   | other |

<a class="anchor" id="other">3.1</a> Korrekt wäre eigentlich "report". "report" ist nicht nur der Dokumenttyp für Reports aller Art, sondern eine Sammelkategorie für alle textbasierten Dokumente, die keinem anderen Typ zugeordnet werden können. "other" ist hingegen die Sammelkategorie (nur) für nicht-textuelle Dokumente, die keinem anderen Typ zugeordnet werden können. Da allerdings "other" schon lange als Sammelkategorie auch für die ansonsten nicht-zuordenbaren textuellen Dokumente in OPUS benutzt wird, bietet es sich aus pragmatischen Gründen an, dieses Mapping beizubehalten.


## Mapping Importformate

| DINI v2.0 | OPUS | BibTeX | Crossref<sup>[4.1](#crossref)</sup> |
| --- | --- | --- | --- |
| Preprint | preprint |  | posted-content > preprint |
| WorkingPaper | workingpaper |  | posted-content > workingpaper |
| Article | article |  | journal-article |
| ResearchArticle | researcharticle |  | _n/a_ |
| ReviewArticle | reviewarticle  |  | _n/a_ |
| Corrigendum | corrigendum |  | _n/a_ |
| DataPaper | datapaper |  | _n/a_ |
| SoftwarePaper | softwarepaper |  | _n/a_ |
| Editorial | editorial |  | _n/a_ |
| LetterToTheEditor | letter |  | _n/a_ |
| ContributionToPeriodical | contributiontoperiodical |  | _n/a_ |
| PeriodicalPart | periodicalpart |  | journal-issue, journal-volume |
| Periodical | periodical |  | journal |
| BookPart | bookpart |  | book-chapter, book-part, book-section |
| Book |  book |  | book, book-set, reference-book, _edited-book_, _monograph_ |
| Monograph | monograph |  | monograph |
| EditedCollection | editedcollection |  | edited-book |
| SourceEdition | sourceedition  |  | _n/a_  |
| StudyThesis | studythesis |  | _n/a_  |
| BachelorThesis | bachelorthesis |  | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| MasterThesis | masterthesis |  | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| PhDThesis | doctoralthesis |  | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| Habilitation | habilitation  |  | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| ConferenceObject | conferenceobject |  | proceedings-series, _proceedings_, _proceedings-article_ |
| ConferenceProceedings | conferenceproceedings |  | proceedings |
| ConferenceSlides | conferenceslides |  | _n/a_ |
| ConferencePaper | conferencepaper |  | proceedings-article  |
| ConferencePoster | conferenceposter |  | _n/a_  |
| MeetingAbstract | conferenceabstract |  | _n/a_  |
| Lecture | lecture |  | _n/a_ |
| Recension | review |  | peer-review |
| Annotation | annotation |  | _n/a_ |
| Patent, Norm, Standard | patent |  | patent |
| Report | report |  | report, report-component, report-series, posted-content > report |
| MusicalNotation | musicalnotation |  | _n/a_ |
| Sound | sound |  | book-track |
| Image | image |  | _n/a_ |
| MovingImage | movingimage |  | _n/a_ |
| CourseMaterial | coursematerial |  | _n/a_ |
| Website | website |  | _n/a_ |
| Software | software |  | _n/a_ |
| ResearchData | researchdata |  | _n/a_ |
| PartOfADynamicWebResource | dynamicwebresourcepart |  | _n/a_ |
| DynamicWebResource | dynamicwebresource |  | _n/a_ |
| Other | other |  | book-series, component, database, dataset, grant, posted-content > letter, posted-content > other, reference-entry, other |

<span class="anchor">n/a</span> Es existiert kein konvergierender Dokumenttyp im Quellformat bzw. Quellsystem<br />
<a class="anchor" id="crossref">4.1</a> Mapping der Crossref-Dokumenttypen beim DOI-basierten Metadaten-Import auf die OPUS 4-Dokumenttypen. Beim Crossref-Dokumenttyp "posted-content" wird zusätzlich der Sub-Dokumenttyp im Feld "subtype" ausgewertet; die Werte des Felds "subtype" stehen in der Tabelle nach dem ">"-Zeichen. Der Crossref-Dokumenttyp "dissertation" dient zur Abbildung aller Hochschulprüfungsarbeiten. Für das granularere Mapping auf die OPUS-Dokumenttypen wird zusätzlich der erste Eintrag im Feld "degree" (degree > 0 > value) herangezogen. Die kursiv dargestellten Crossref-Dokumenttypen werden nur auf den jeweiligen OPUS-Dokumenttyp gemappt, wenn der granularere Dokumenttyp in der jeweiligen OPUS-Instanz nicht verfügbar ist.
