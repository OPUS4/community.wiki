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
| kapitalisiert | patent | Patent, Norm, Standard |  <!--neu--><sup>[zurückgestellt](#patent)</sup> | <!--patent--> |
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
| Preprint | preprint | unpublished | INPR | rT<sup>[rT](#resource-type)</sup>: Preprint<br />rTG<sup>[rTG](#resource-type-general)</sup>: Preprint | journal_paper |
| WorkingPaper | workingpaper | techreport | RPRT | rT: Working Paper<br />rTG: Text</font> | working_paper |
| Article | article | article | JOUR | rT: Article<br />rTG: JournalArticle | journal_paper |
| ResearchArticle | researcharticle | article | JOUR | rT: Research Article<br />rTG: JournalArticle | journal_paper |
| ReviewArticle | reviewarticle  | article | JOUR | rT: Review Article<br />rTG: JournalArticle | journal_paper |
| Corrigendum | corrigendum | article | JOUR | rT: Corrigendum<br />rTG: JournalArticle | journal_paper |
| DataPaper | datapaper | article | JOUR | rT: Data Paper<br />rTG: DataPaper | journal_paper |
| SoftwarePaper | softwarepaper | article | JOUR | rT: Software Paper<br />rTG: JournalArticle | journal_paper |
| Editorial | editorial | article | JOUR | rT: Editorial<br />rTG: JournalArticle | journal_paper |
| LetterToTheEditor | letter | article | JOUR | rT: Letter To The Editor<br />rTG: JournalArticle | journal_paper |
| ContributionToPeriodical | contributiontoperiodical | article | MGZN | rT: Contribution To A Periodical<br />rTG: Text | journal_paper |
| PeriodicalPart | periodicalpart | article | JOUR | rT: Part Of A Periodical<br />rTG: JournalArticle | journal_paper |
| Periodical | periodical | article | JFULL | rT: Periodical<br />rTG: Journal | other |
| BookPart | bookpart | incollection | CHAP | rT: Part Of A Book <br />rTG: BookChapter | book_part |
| Book |  book | book | BOOK | rT: Book<br />rTG: Book | book |
| Monograph | monograph | book | BOOK | rT: Monograph<br />rTG: Book | book |
| EditedCollection | editedcollection | book | EDBOOK | rT: Edited Collection<br />rTG: Book | book |
| SourceEdition | sourceedition  | book | EDBOOK | rT: Source Edition<br />rTG: Book | book |
| StudyThesis | studythesis | misc | THES | rT: Study Thesis<br />rTG: Text | thesis |
| BachelorThesis | bachelorthesis | mastersthesis | THES | rT: Bachelor Thesis<br />rTG: Text | thesis |
| MasterThesis | masterthesis | mastersthesis | THES | rT: Master Thesis<br />rTG: Text | thesis |
| PhDThesis | doctoralthesis | phdthesis | THES | rT: PhD Thesis<br />rTG: Dissertation | thesis |
| Habilitation | habilitation  | phdthesis | THES | rT: Habilitation<br />rTG: Dissertation | thesis |
| ConferenceObject | conferenceobject | inproceedings | CPAPER | rT: Conference Object<br />rTG: Text | conference_paper |
| ConferenceProceedings | conferenceproceedings | proceedings | CONF | rT: Conference Proceedings<br />rTG: ConferenceProceeding | conference_paper |
| ConferenceSlides | conferenceslides | inproceedings | SLIDE | rT: Conference Slides<br />rTG: Presentation | conference_paper |
| ConferencePaper | conferencepaper | inproceedings | CPAPER | rT: Conference Paper<br />rTG: ConferencePaper | conference_paper |
| ConferencePoster | conferenceposter | inproceedings | CPAPER | rT: Conference Poster<br />rTG: Poster | conference_paper |
| MeetingAbstract | conferenceabstract | inproceedings | ABST | rT: Meeting Abstract<br />rTG: Text | conference_paper |
| Lecture | lecture | misc | GEN | rT: Lecture<br />rTG: Text | other |
| Recension | review | misc | GEN | rT: Recension<br />rTG: Text | other |
| Annotation | annotation | misc | LEGAL | rT: Annotation<br />rTG: Text | other |
| Patent, Norm, Standard | <!--patent--><sup>[zurückgestellt](#patent)</sup> | <!--misc--> |<!-- PAT--> | <!--rT: Patent<br />rTG: Standard--> | <!--other--> |
| Report | report | techreport | RPRT | rT: Report<br />rTG: Report | other |
| MusicalNotation | musicalnotation | misc | MUSIC | rT: Musical Notation<br />rTG: Other | other |
| Sound | sound | misc | SOUND | rT: Sound<br />rTG: Sound | other |
| Image | image | misc | ADVS | rT: Image<br />rTG: Image | other |
| MovingImage | movingimage | misc | VIDEO | rT: Moving Image<br />rTG: Audiovisual | other |
| CourseMaterial | coursematerial | misc | GEN | rT: Course Material<br />rTG: Text | other |
| Website | website | misc | WEB | rT: Website<br />rTG: Other | other |
| Software | software | misc | COMP | rT: Software<br />rTG: Software | other |
| ResearchData | researchdata | misc | GEN | rT: Research Data<br />rTG: Dataset | other |
| PartOfADynamicWebResource | dynamicwebresourcepart | misc | BLOG | rT: Part Of A Dynamic Online Resource<br />rTG: Other | other |
| DynamicWebResource | dynamicwebresource | misc | BLOG | rT: Dynamic Online Resource<br />rTG: Other | other |
| Other | other | misc | GEN | rT: Other<br />rTG: Other | other |

<a class="anchor" id="record-and-list">2.1</a> Einzeltreffer- und Listenexport aus OPUS 4<br />
<a class="anchor" id="datacite">2.2</a> Format für die Registrierung von DOIs in DataCite Fabrica. Der Dokumenttyp wird über das Element "resourceType" unter Angabe des Attributs "resourceTypeGeneral" abgebildet.
  <br />
<a class="anchor" id="metatags">2.3</a> Meta-Tags im HTML-Quellcode der Frontdoor für die Indexierung durch Suchmaschinen <br />
<a class="anchor" id="resource-type">rT</a> resourceType. Bislang hatte DataCite für resourceType die Verwendung der Terme der CASRAI Publications resource type list nahegelegt (vgl. DataCite Metadata Schema v4.3). Dieses Vokabular gibt es nicht mehr. DataCite spricht mit dem DataCite Metadata Schema v4.4 keine Empfehlung für ein konkretes Vokabular mehr aus. In OPUS 4 werden daher nun die Terme des Gemeinsamen Vokabulars als resourceTypes verwendet.<br />
<a class="anchor" id="resource-type-general">rTG</a> resoureTypeGeneral. Ein kontrolliertes Vokabular für die Bezeichnung des Dokumenttyps, das von DataCite festgelegt wird. Dieses wurde mit dem DataCite Metadata Schema v4.4 vor allem um klassische Dokumenttypen wie Book oder Journal Report erweitert (vgl. https://wiki.tib.eu/confluence/display/pid/2021/04/14/Erweiterungen+im+DataCite+Metadata+Schema+4.4). Wo zutreffend, wurde der resourceTypeGeneral auf einen der neuen Dokumenttypen umgestellt.


## Mapping OAI-PMH-Formate (Export)

| DINI v2.0 | OPUS | MARCXML<sup>[3.1](#marc)</sup> | OpenAIRE v3 (OAI-DC) |
| --- | --- | --- | --- |
| Preprint | preprint | a m | preprint |
| WorkingPaper | workingpaper | a m | workingPaper |
| Article | article | a a | article |
| ResearchArticle | researcharticle | a a | article |
| ReviewArticle | reviewarticle | a a | article |
| Corrigendum | corrigendum | a a | article |
| DataPaper | datapaper | a a | article |
| SoftwarePaper | softwarepaper | a a | article |
| Editorial | editorial | a a | article |
| LetterToTheEditor | letter | a a | article |
| ContributionToPeriodical | contributiontoperiodical | a a | contributionToPeriodical |
| PeriodicalPart | periodicalpart | a b | other<sup>[3.2](#other)</sup> |
| Periodical | periodical | a s | other<sup>[3.2](#other)</sup> |
| BookPart | bookpart | a a | bookPart |
| Book |  book | a m | book |
| Monograph | monograph | a m | book |
| EditedCollection | editedcollection | a m | book |
| SourceEdition | sourceedition  | a m | book |
| StudyThesis | studythesis | a m | other<sup>[3.2](#other)</a></sup> |
| BachelorThesis | bachelorthesis | a m | bachelorThesis |
| MasterThesis | masterthesis | a m | masterThesis |
| PhDThesis | doctoralthesis | a m | doctoralThesis |
| Habilitation | habilitation  | a m | doctoralThesis |
| ConferenceObject | conferenceobject | a a | conferenceObject |
| ConferenceProceedings | conferenceproceedings | a m | conferenceObject |
| ConferenceSlides | conferenceslides | g m | conferenceObject |
| ConferencePaper | conferencepaper | a a | conferenceObject |
| ConferencePoster | conferenceposter | k m | conferenceObject |
| MeetingAbstract | conferenceabstract | a a | conferenceObject |
| Lecture | lecture | a m | lecture |
| Recension | review | a m | review |
| Annotation | annotation | a m | annotation |
| Patent, Norm, Standard | <!--patent--><sup>[zurückgestellt](#patent)</sup> | | <!--patent--> |
| Report | report | a m | report |
| MusicalNotation | musicalnotation | c m | other<sup>[3.2](#other)</sup> |
| Sound | sound | l m | other |
| Image | image | k m | other |
| MovingImage | movingimage | g m | other |
| CourseMaterial | coursematerial | a m | other<sup>[3.2](#other)</sup> |
| Website | website | m i | other |
| Software | software | m m | other |
| ResearchData | researchdata | m m | other |
| PartOfADynamicWebResource | dynamicwebresourcepart | m i | other |
| DynamicWebResource | dynamicwebresource | m i | other |
| Other | other | a m | other |

<a class="anchor" id="marc">3.1</a> Hier dargestellt ist die Codierung an den beiden Leader-Positionen 6 und 7. Zur Bedeutung der Codes s. https://www.loc.gov/marc/bibliographic/bdleader.html. Darüber hinaus wird der DINI-Dokumenttyp im MARC-Feld 655 04 $a ausgegeben.<br />
<a class="anchor" id="other">3.2</a> Korrekt wäre eigentlich "report". "report" ist nicht nur der Dokumenttyp für Reports aller Art, sondern eine Sammelkategorie für alle textbasierten Dokumente, die keinem anderen Typ zugeordnet werden können. "other" ist hingegen die Sammelkategorie (nur) für nicht-textuelle Dokumente, die keinem anderen Typ zugeordnet werden können. Da allerdings "other" schon lange als Sammelkategorie auch für die ansonsten nicht-zuordenbaren textuellen Dokumente in OPUS benutzt wird, bietet es sich aus pragmatischen Gründen an, dieses Mapping beizubehalten.


## Mapping Importformate

| DINI v2.0 | OPUS | BibTeX | Crossref<sup>[4.1](#crossref)</sup> |
| --- | --- | --- | --- |
| Preprint | preprint | _n/a_ | posted-content > preprint |
| WorkingPaper | workingpaper | unpublished | posted-content > workingpaper |
| Article | article | article | journal-article |
| ResearchArticle | researcharticle | _n/a_ | _n/a_ |
| ReviewArticle | reviewarticle  | _n/a_ | _n/a_ |
| Corrigendum | corrigendum | _n/a_ | _n/a_ |
| DataPaper | datapaper | _n/a_ | _n/a_ |
| SoftwarePaper | softwarepaper | _n/a_ | _n/a_ |
| Editorial | editorial | _n/a_ | _n/a_ |
| LetterToTheEditor | letter | _n/a_ | _n/a_ |
| ContributionToPeriodical | contributiontoperiodical | _n/a_ | _n/a_ |
| PeriodicalPart | periodicalpart | _n/a_ | journal-issue, journal-volume |
| Periodical | periodical | _n/a_ | journal |
| BookPart | bookpart | inbook, incollection | book-chapter, book-part, book-section |
| Book |  book | book, booklet | book, book-set, reference-book, _edited-book_, _monograph_ |
| Monograph | monograph | _n/a_ | monograph |
| EditedCollection | editedcollection | _n/a_ | edited-book |
| SourceEdition | sourceedition  | _n/a_ | _n/a_  |
| StudyThesis | studythesis | _n/a_ | _n/a_  |
| BachelorThesis | bachelorthesis | _n/a_ | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| MasterThesis | masterthesis | mastersthesis | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| PhDThesis | doctoralthesis | phdthesis | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| Habilitation | habilitation  | _n/a_ | dissertation _+ degree_, posted-content > dissertation _+ degree_ |
| ConferenceObject | conferenceobject | conference, inproceedings | proceedings-series, _proceedings_, _proceedings-article_ |
| ConferenceProceedings | conferenceproceedings | proceedings | proceedings |
| ConferenceSlides | conferenceslides | _n/a_ | _n/a_ |
| ConferencePaper | conferencepaper | _n/a_ | proceedings-article  |
| ConferencePoster | conferenceposter | _n/a_ | _n/a_  |
| MeetingAbstract | conferenceabstract | _n/a_ | _n/a_  |
| Lecture | lecture | _n/a_ | _n/a_ |
| Recension | review | _n/a_ | peer-review |
| Annotation | annotation | _n/a_ | _n/a_ |
| Patent, Norm, Standard | <!--patent--><sup>[zurückgestellt](#patent)</sup> | _n/a_ | <!--patent--> |
| Report | report | manual, techreport | report, report-component, report-series, posted-content > report |
| MusicalNotation | musicalnotation | _n/a_ | _n/a_ |
| Sound | sound | _n/a_ | book-track |
| Image | image | _n/a_ | _n/a_ |
| MovingImage | movingimage | _n/a_ | _n/a_ |
| CourseMaterial | coursematerial | _n/a_ | _n/a_ |
| Website | website | _n/a_ | _n/a_ |
| Software | software | _n/a_ | _n/a_ |
| ResearchData | researchdata | _n/a_ | _n/a_ |
| PartOfADynamicWebResource | dynamicwebresourcepart | _n/a_ | _n/a_ |
| DynamicWebResource | dynamicwebresource | _n/a_ | _n/a_ |
| Other | other | misc | book-series, component, database, dataset, grant, posted-content > letter, posted-content > other, reference-entry, other |

<span class="anchor">n/a</span> Es existiert kein konvergierender Dokumenttyp im Quellformat bzw. Quellsystem<br />
<a class="anchor" id="crossref">4.1</a> Mapping der Crossref-Dokumenttypen beim DOI-basierten Metadaten-Import auf die OPUS 4-Dokumenttypen. Beim Crossref-Dokumenttyp "posted-content" wird zusätzlich der Sub-Dokumenttyp im Feld "subtype" ausgewertet; die Werte des Felds "subtype" stehen in der Tabelle nach dem ">"-Zeichen. Der Crossref-Dokumenttyp "dissertation" dient zur Abbildung aller Hochschulprüfungsarbeiten. Für das granularere Mapping auf die OPUS-Dokumenttypen wird zusätzlich der erste Eintrag im Feld "degree" (degree > 0 > value) herangezogen. Die kursiv dargestellten Crossref-Dokumenttypen werden nur auf den jeweiligen OPUS-Dokumenttyp gemappt, wenn der granularere Dokumenttyp in der jeweiligen OPUS-Instanz nicht verfügbar ist.

<a class="anchor" id="patent">**HINWEIS ZUM DOKUMENTTYP PATENT:**</a> Der Dokumenttyp "Patent" konnte nicht in die OPUS-Version 4.8.1 implementiert werden, weil es zu Konflikten mit den Angaben zu Patenten bei den anderen Dokumenttypen kommt. Diese müssen zunächst gelöst werden, um anschließend das Patent als eigenständigen Dokumenttyp umsetzen zu können.