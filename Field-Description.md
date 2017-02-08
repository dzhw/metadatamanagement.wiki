# Field Description
<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->



- [DataAcquisitionProject](#dataacquisitionproject)
- [Study](#study)
	- [Release](#release)
- [Survey](#survey)
- [DataSet](#dataset)
	- [SubDataSet](#subdataset)
- [Variable](#variable)
	- [FilterDetails](#filterdetails)
	- [GenerationDetails](#generationdetails)
	- [Distribution](#distribution)
		- [Statistics](#statistics)
		- [Histogram](#histogram)
		- [Missing](#missing)
		- [ValidResponse](#validresponse)
- [Question](#question)
- [TechnicalRepresentation](#technicalrepresentation)
- [Instrument](#instrument)
- [InstrumentAttachmentMetadata](#instrumentattachmentmetadata)
- [RelatedPublication](#relatedpublication)


<!-- /TOC -->


???

### DataAcquisitionProject
| Field |      Description      |
|------------|:---------------------------|
| id         |  IDs der Study werden händisch vergeben und aus dieser [Tabelle](https://github.com/dzhw/metadatamanagement-io/wiki/unterlagen/study_ids.xlsx) entnommen|

### Study
| Field |      Description      |
|------------|:---------------------------|
| id | Ist die gleiche wie die des DataAcquesitionProject (DAP) |
| dataAcquisitionProjectId | Ist die gleiche wie die der ID |
| title | Titel der Studie |
| description | Beschreibung der Studie|
| institution| Wer hat die Studie durchgeführt?|
| surveySeries | Zu welcher Erhebungsreihe gehört die Studie? |
| sponsor| Wer hat die Studie finanziert? |
| citationHint | Wie soll die Studie zitiert werden? |
| authors | Wer sind die Autoren? |
| accessWays| "download-cuf", "download-suf", "remote-desktop-suf", "onsite-suf", "not-accessible" |
| dataAvailability | DE: "Verfügbar", "In Aufbereitung", "Nicht Verfügbar" ; EN: "Available", "In preparation", "Not available" |
| surveyDesign | DE: "Querschnitt", "Panel" ; EN: "Cross-Section", "Panel" |

#### Release
| Field |      Description      |
|------------|:--------------------------|
| version    | Hauptversionsnummer. Nebenversionsnummer. Revisionsnummer |
| doi | 	Die aktuelle DOI dieser Studie |
| date |Veröffentlichungsdatum in folgendem Format jjjj-mm-tt(z.B. 2011-12-23)|
| notes | 	Notizen was sich verändert hat seit der letzten Version |

### Survey
| Field |      Description      |
|------------|:--------------------------|
| id         | DAP-id + "-" + "sy" + "Durchnummerierung" |
| number | "Durchnummerierung" |                          |
| title | Titel der Erhebung |
| fieldPeriod | Start- und Endzeitpunkt der Erhebung in folgendem Format jjjj-mm-tt (z.B. 2011-12-23)|
| population | Kurzbeschreibung der Grundgesamtheit |
| sample | Kurzbeschreibung der Stichprobe |
| surveyMethod | ?? |
| grossSampleSize|Bruttostichprobengröße (ganzzahlig) |
| sampleSize| Nettostichprobengröße (ganzzahlig)|
| responseRate| ?? |

### DataSet
| Field |      Description      |
|------------|:--------------------------|
| id         | DAP-id + "-" + "ds" + "Durchnummerierung" |
| number | "Durchnummerierung" |
| description | Kurzebeschreibung des Datensatzes |
| surveyNumbers | Nummern der zum Datensatz gehörenden Erhebungen  |

#### SubDataSet
| Field |      Description      |
|------------|:--------------------------|
| name | Dateiname des "physikalischen" Datensatzes ohne Dateikürzel |
| description | Label des Datensatzes |
| type | DE: "Personendatensatz", "Episodendatensatz"; EN: "Personal Record", "Episode Record"|
| format | DE: "breit", "lang"; EN: "wide", "long"|
| accessWay | "download-cuf", "download-suf", "remote-desktop-suf", "onsite-suf" |
| numberOfObservations| ?? |
| numberOfAnalyzedVariables| ?? |
| dataSetNumber| Nummer des zugehöreigen Datensatzes |

### Variable
| Field |      Description      |
|------------|:--------------------------|
| id         | DAP-id + "-" + Name der Variable  |
| dataType | DE: "string", "datum" oder"numerisch"; EN: "string", "date" oder "numeric" |
| scaleLevel | wenn dataType numerisch oder string, DE: "nominal", "ordinal" oder "kontinuierlich", EN: "nominal", "ordinal" oder "continous"; "ordinal" wenn dataType datum ??? |
| name | Name der Variable |
| annotations | Anmerkungen zur Variablen |
| label | Variablenlabel |
| accessWays | "download-cuf", "download-suf", "remote-desktop-suf", "onsite-suf", "not-accessible" |
| surveyNumbers | Nummern der zugehörigen Surveys |
| panelIdentifier | ??|
| indexInDataSet | ?? |
| dataSetNumber | Nummern der zugehörigen Datensätze |
| dataSetId | IDs der zugehörigen Datensätze |
| dataAcquisitionProjectId | IDs der Study werden händisch vergeben und aus dieser [Tabelle](https://github.com/dzhw/metadatamanagement-io/wiki/unterlagen/study_ids.xlsx) entnommen |

#### RelatedQuestion
| Field |      Description      |
|------------|:--------------------------|
| instrumentNumber | Instrument Nummer, der zu der Variable gehörenden Frage.|
| questionNumber | Nummer, der zu der Variable gehörenden Frage.  |
| relatedQuestionStrings | Text der den Frageinhalt der Variable darstellt. Also Fragetext der dazugehörigen Frage plus evtl. weitere Ausführungen wie beispielsweise der Itemtext (bei Itembatterien) oder die Antworttext (bei Mehrfachnennungen). |

#### FilterDetails
| Field |      Description      |
|------------|:--------------------------|
| expression | Regel die in der angegeben "Sprache" (.expressionLanguage) beschreibt welche Teilpopulation zu dieser Variable hingefiltert wurde. Hierbei werden auch verschachtelte Filterführung beachtet, zumindest wenn es eine PAPI-befragung war. |
| description | Verbalisierte Beschreibung des Variablenfilters |
| expressionLanguage | "Stata" oder "SpEL" |

#### GenerationDetails
| Field |      Description      |
|------------|:--------------------------|
| description | Beschreibung wie die Variable erzeugt wurde, wenn sie nicht direkt aus dem Fragebogen abgelesen werde kann. Ausführlichere Details wie diese Beschreibung auszusehen hat, bitte hier nachschauen ??? |
| rule | Regel die in der angegeben "Sprache" (.ruleExpressionLanguage) beschreibt wie die Variable erzeugt wurde.t |
| ruleExpressionLanguage | "Stata" oder "R" |

#### Distribution
| Field |      Description      |
|------------|:--------------------------|
| totalAbsoluteFrequency | ?? |
| totalValidAbsoluteFrequency | ?? |
| totalValidRelativeFrequency | ?? |

##### Statistics
| Field |      Description      |
|------------|:--------------------------|
| minimum | ?? |
| maximum | ?? |
| median | ?? |
| firstQuartile | ?? |
| thirdQuartile | ?? |

##### Histogram
| Field |      Description      |
|--------------|:--------------------------|
| numberOfBins |  ?? |
| start        |  ?? |

##### Missing
| Field |      Description      |
|------------|:--------------------------|
| code | ?? |
| label | ?? |
| absoluteFrequency |?? |
| relativeFrequency | ?? |
| validRelativeFrequency | ?? |

##### ValidResponse
| Field |      Description      |
|------------|:--------------------------|
| label | ?? |
| absoluteFrequency | ?? |
| relativeFrequency | ?? |
| validRelativeFrequency | ?? |
| value | ??|

### Question
| Field |      Description      |
|------------|:--------------------------|
| id         | DAP-id + "-" + Instrument-id + "-" + Nummer der Frage  |
| number | Nummer der Frage |
| questionText | "Übergreifender" Fragetext, bei Itembatterien oder komplexen Fragen der einleitende Fragetext. Bei "einfachen" Fragetypen der komplette Fragetext. |
| instruction | Anweisungstext einer Frage |
| introduction | Einleitungstext einer Frage |
| type | DE: "Einfachnennung", "Offen", "Mehrfachnennung", "Itembatterie" oder "Matrix"; EN: "Single Choice", "Open", "Multiple Choice", "Item Set" oder "Grid" |
| additionalQuestionText | 	Enthält alle Frage- und Antwortelemente, welche eine Frage umfasst. |
| imageType | "png"  |
| topic | Enthält den Themenblock in dem die Frage im Instrument eingeordnet ist (idealerweise direkt aus Instrument entnehmbar). |
| instrumentNumber | Nummer, des zu der Frage zugehörigen Instrumentes |
| successorNumbers | Nummern der nachfolgenden Fragen

#### TechnicalRepresentation
| Field |      Description      |
|------------|:--------------------------|
| type | Herkunft des Codeschnipsels (z.B. "ZOFAR-Question Markup Language") |
| language | technische Sprache des Codeschnipsels (z.B. XML) |
| source |  Codeschnipsel um Frage technisch abbilden zu können (z.B. QML-Schnipsel). |

### Instrument
| Field |      Description      |
|------------|:--------------------------|
| id         | DAP-id + "-" + "ins" + "Durchnummerierung" |
| number | "Durchnummerierung" |
| title | Titel des Instrumentes |
| description | Beschreibung des Instrumentes  |
| type | PAPI, CAPI, CATI oder CAWI |
| surveyNumbers | Nummern, der zu den Instrumenten gehörenden Surveys |
| dataAcquisitionProjectId | IDs der Study werden händisch vergeben und aus dieser [Tabelle](https://github.com/dzhw/metadatamanagement-io/wiki/unterlagen/study_ids.xlsx) entnommen|

#### InstrumentAttachmentMetadata
| Field |      Description      |
|------------|:--------------------------|
| instrumentId | DAP-id + "-" + "ins" + "Durchnummerierung" |
| instrumentNumber | "Durchnummerierung" |
| dataAcquisitionProjectId | IDs der Study werden händisch vergeben und aus dieser [Tabelle](https://github.com/dzhw/metadatamanagement-io/wiki/unterlagen/study_ids.xlsx) entnommen |
| type | DE: Fragebogen, Filterdiagramm, Variablenfragebogen, Sonstige; EN: Questionnaire, Question Flow, Variable Questionnaire, Other |
| title | ?? |
| fileName | Name der Datei |

### RelatedPublication
| Field |      Description      |
|------------|:--------------------------|
| id         | Von Citavi erzeugter Bibtexkey |
| sourceReference | Quellenangabe der Artikels |
| publicationAbstract | Abstract wenn vorhanden |
| doi | "Digital Object Identifier" des Artikels|
| sourceLink | Link zu Quelle der Artikels, falls keine DOI vorhanden |
| title | Titel des Artikels|
| authors | Autor des Artikels |
| year |Erscheinungsjahr |
| abstractSource | ?? |
