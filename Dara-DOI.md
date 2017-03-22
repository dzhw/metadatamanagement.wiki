## General Information about the da|ra DOI Registration

The following image shows the process of a dara DOI Registration and how someone can access the doi metadata. For more detailed information take a look into the two pdf files in the section "da|ra Webservice (API)": https://www.da-ra.de/de/technische-informationen/doi-registrierung/

![dara DOI Registration](images/dara-registration.png)

Here is a XML example for a DOI registration:
[Registration Example](examples/dara/registration.xml)

## Required fields
It is necessary that some required fields for an registration or update are given in the xml upload:
* Genereller Ressourcentyp
* Titel
* Creator
* Person
* Institution
* URL
* Veröffentlichungsdatum
* Verfügbarkeit (kontrolliert)

Here is an XML for a DOI Registration with just the required field:
[Minimum Registration Example (just required field)](examples/dara/registration_minimum.xml)

Take a look for more information here (Kurzbeschreibungen (pdf)): https://www.da-ra.de/de/technische-informationen/doi-registrierung/

You can find the dara.xsd schema here: https://www.da-ra.de/de/technische-informationen/doi-registrierung/

