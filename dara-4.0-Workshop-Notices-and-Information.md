# Notizen zum da|ra DOI 4.0 Workshop #

## Tag 1 ##

## Allgemeine Änderungen ##
- 600.000 DOIs bisher vergeben
- Version 3.1 von 2013 / 2014
- Änderungen 4.0 basierend auf DataCite Änderungen und eigenen Erfahrungen
- DataCite hat nun den Publisher hinzugefügt haben (Pflichtfeld), diese Änderung ist nun auch in da|ra 4.0 (kein Pflichtfeld) vorhanden
- Version 4.0 soll ab dem 01. Dezember 2017 kommen
- language Attribute, falls Sprachabhängige Informationen vorhanden sind
- Freitext Felder (Erhebungsmodus)

## Folgende Punkte sind in 4.0 neu ##
- new metadata properties
- renamings
- new and updated conrolled vocabularies
- standerdized language codes
- multilingual support

## Renamings ##
- rightsText > freetext
- availabilityText > freetext
- modefree > freetext
- glPlace > publicationPlace

## List of all Controlled Vocabularies ##
### Compatible to DataCite ###
- resourceType
- contributorType
- (audio / visual -> audioVisual)

- timeDimensionControlled
- collectionModeControlled (DOI -> ModeOfCollection; Notiz: Mehr als eine Erhebungsmethode pro Studie)
- unitType (DDI orientiert)

- pidType (Neuer Type: IGSN)
- descriptionType

- schemaIdentifierType
- licenceControlled

- titleType
- availabilityConztolled
- docType
- relationType

__Values sind keine IDs mehr, sondern Human readable!__


## Language Codes ISO 639-1 (2 Letter Code) und 639-3 (3 letter Code) ##
- Default Setting ist English, aber es können alle Sprachen angegeben werden
- Es gibt Felder, die pro Sprache nur einmal ausgefüllt werden müssen und es gibt Felder, die innerhalb einer Sprache wiederholt gefüllt werden können


## Technische Umsetzung des Schemas ##
__Drei Schemas__
- Create / Edit form
- Metadata upload
- Web service (API)

## Es werden unterschiedliche XML Beispiele vorgestellt und die Unterschiede 3.1 zu 4.0 ##
- Daten -> DB -> DataCite Valides XML wird erzeugt -> Wenn Valide, positive Rückmeldung von DataCite -> Speicherung / OK
- Neues Element: fundingReference (es können mehrere Angegeben werden. Kann eine Person, aber auch eine Institution sein)
- availability statt einer Zahl nun human readable (z.B. OnSite)
  - embargoDate nun ein neuer Teil von availability

## Frage- und Diskussionsrunde 1 ##
__Was bekommt eine DOI (Unser Ansatz: Study = Collection, DataSet = Collection, Subdataset)?__
- Collection meint: Verschiedene Typen. Wenn wir nur den Typ Datensatz haben, dann nur Datensatz angeben und NICHT Collection (auch bei DataSet und Study), auch wenn es eine Art von Collection irgendwo ist.
- Jede DOI benötigt ein eigenes XML
- Mit dem Attribut Relation kann eine DOI auf eine andere verweisen (Sub-DOIs)
- NO SEMANTANTICS, es wird dringend abgeraten, Sub-DOIs vom aufbau erkenntlich zu machen. Man sollte jede DOI einfach erzeugen und in Relation stellen

__Prozess, wenn Daten kurzzeitig nicht verfügbar sind? Bzw. Wie ist der Prozess angedacht?__
- Nichts an der DOI ändern. Nicht die availibility ändern. Diese meint die grundsätzliche Verfügbarkeit der Daten, nicht die technische Verfügbarkeit, wenn wir Daten aktualisieren. Solange die DOI URL auflösbar ist und auf unserer Seite steht "Daten werden kurz aktualisiert", ist alles in Ordnung und ausreichend.

__Release 4.0?__
- Dezember 2017

__Wenn der Release 4.0 im Dez 2017 ist, wann gibt es dafür Testserver?__
- Am 18.09. fängt die öffentliche Testphase an und endet am 30.11. Ab dem 18.09 gibt es die PDFs und sonstige technische Dokumentation

__Publisher ist bei DataCite ein Pflichtfeld, aber nicht bei Dara?__
- Publisher ist kein Pflichtfeld, obwohl DataCite es unbedingt braucht. Bisher wird es automatisch gefüllt durch andere Felder. Es wird vorgeschlagen, dass Publisher in 4.0 ein Pflichtfeld werden sollte, anstatt instransparent gefüllt werden.
- Ein Kompromiss, da einige Kunden das Feld nicht angeben wollen

__Ein Datensatz mit zwei Publisher?__
- Nein. Pro Datensatz nur eine DOI und nur ein Publisher.

__Wer migriert die Metadaten von 3.1 nach 4.0?__
- Die Entwickler von Gesis.
- Keine Gewähr, dass es fehlerfrei ist
- Alle müssen die DOIs selbst prüfen nach der Migration der Bestandsdaten

__Ist Version 4.0 ab 01. Dezember 2017 Pflicht?__
- Ja, DOIs mit Version 3.1 funktionieren nur noch bis zum 30.11.2017. Danach MUSS auf Version 4.0 geupdated werden und DOIs mit Version 4.0 registriert werden.

## Notizen zur Eingabemaske ##
__Hinweis__: Es gibt noch keine Vollständigkeit. Es wird eine WIP Version präsentiert. Dabei wird sich auf das Web Formular für das Anlegen neuer DOIs beschränkt.
- Search-as-you-type bei Sprachauswahl
- Publisher kann eine Person oder eine Institution sein. Wählt man Institution aus, füllt alles aus, ändert es auf Person, gehen alle Daten der Institution verloren, da die letzten Daten immer gewinnen.


## Frage- und Diskussionsrunde 2 ##
__Anmerkungen zur Multilingualität__
- Mehrsprachigkeit sollte auf einer Seite
- Resourcen können auch Multilingual

__Warum so reiche Metadaten? B2Find hat nicht alle Daten?__
- Erkenntnis, dass da|ra nicht zur Suche genutzt werden
- Haben sich erst selbst ge-harvested
- B2Find entwickelte eigenes Metadatenschemata. Nicht alle Metdaten liegen bei B2Find, weil B2Find auf die einzelnen Anbieter von Metadaten zugeht. Ging bisher nicht nach da|ra
- Unterschiedliche Metadatenschema führt dazu, dass nicht alle Metdaten übertragen werden können.
- Google ging auf da|ra zu, und bat um Metadaten

__Hinweis zu Datensuchportal von Gesis__
- [Gesis Data Search](http://datasearch.gesis.org)

__Wie oft werden, welche Felder verwendet? Welche Felder lohnen sich zu füllen?__
- Es gibt keine konkrete Aussagen über die Felder.
- Es wird darüber diskutiert, dass es ein Henne / Ei Problem ist. Werden die Felder gefüllt, wenn sie da sind? Oder werden die Felder nicht gefüllt, weil sie nirgends angezeigt werden?

__Wo sucht der Sozialwissenschaftler?__
- Frage wird in den Raum geworfen, aber nicht wirklich beantwortet.

## Tag 2 ##

## Notizen zum XML Upload ##
- Best Practies: Alphanumerische DOIs ohne Semantik
- XML muss in UTF-8 verschickt werden, sowie in den Body des Request
- In der Response wird jetzt die registrierten DOI zurück geliefert

__Live Demo__:
  - Jedes Update wird bei DataCite gespeichert, jedoch nicht bei da|ra. Die Updates sind jedoch nicht bei DataCite sichtbar, aber sie liegen vor.
  - Primärschlüssel für die eindeutige Identifizierung von Objekten. Je granularer (wie beim DZHW), um so mehr Eigenverwaltung ist notwendig, um die korrekten Schlüssel zu verwenden für ein Update
  - Version ist ein Pflichtfeld (steht anders in der 3.1 Dokumentation) und sollte für die 4.0 als Pflichtfeld behandelt werden.
  - Batch Files/Aufträgee: Reihenfolge für Relationen ist egal. Es können alle DOIs auf einmal registriert werden. Die Relationen (Sub-DOIs) werden nicht geprüft, sondern nur die XML Files als solche.
  - Größere Mengen von XML Files in einem Upload (1000 und aufwärts) bitte da|ra vorher bescheid sagen, damit sie dafür sorgen, dass die Technik bereit steht
  - DOIs werden regelmäßig auf den Testsystem automatisch gelöscht
    - Daher ist möglich DOIs auf dem Testsystem manuell zu löschen
  - Fazit: Die API ändert sich nicht, nur die XML als solche werden sich mit der 4.0 ändern

## Frage- und Diskussionsrunde 3 ##
__Es gibt Publikationen, die inhaltlich aufeinander aufbauen. Gibt es einen eleganter Weg für die Verschlagwortung?__
- Mit Hilfe des XML geht es noch am besten.

__Gibt es eine Funktion, um sich seine ganzen Metadaten runterladen kann?__
- Ja es gibt sie, aber versteckt. Potentiell kann sie auch zur Verfügung gestellt werden.

__Citavi Daten werden nicht so gut angenommen?__
- Basic sollten ankommen, aber die Keywords eben nicht, sowie die Abstracts.
- DOI auf Landing Page, damit Citavi die DOI abgreifen kann
- Welche Daten DataCita von Citavi speichert ist unbekannt.
- Über das XML könnte noch am ehesten Citavi Details übermittelt werden
- Die Unterschied zwischen DataCite und da|ra ist, dass DataCite ein generischer Anbieter ist. Daher hat da|ra mehr, bzw. etwas andere Datenfelder, die füllt werden können. da|ra ist auf sozialwissenschaftliche Daten spezialisiert.

## Notizen zum Zeitplan des da|ra Zeitplans für 4.0 ##
- Testphase: 18. September 2017 bis zum 15. November 2017 mit Testumgebung, neues XSD Schema, Beispiele und Entwurf des Technical Reports kann Feedback gegeben werden
- Letzte Änderungen bis zum 30. November 2017
- Release da|ra Version 4.0 am 01. Dezember 2017
- Frage zur Kommunikation für Feedback: Der Weg für das Feedback muss noch geklärt werden.