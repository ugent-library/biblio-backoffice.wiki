# Validation rules for individual fields

## DOI

* **internal name**: doi
* **type**: string
* **required**: false
* **repeatable**: false

## Title

* **internal name**: title
* **type**: string
* **required**: only when **status** is **public**
* **repeatable**: false

## Alternative title

* **internal name**: title
* **type**: string
* **required**: false
* **repeatable**: false

## Languages

* **internal name**: language
* **type**: array of strings
* **required**: false
* **repeatable**: true

## Publishing status

* **internal name**: publication_status
* **type**: enumeration. Only one selection possible
* **possible values**:
  * Unpublished
  * Accepted
  * Published
* **required**: false
* **repeatable**: false

## "Published while none of the authors are employed at UGent"

* **internal name**: extern
* **type**: boolean
* **default value**: false
* **required**: false
* **repeatable**: false

## Publication year

* **internal name**: year
* **type**: string formatted as either YYYY or "s.d."
* **required**: only when **status** is **public**
* **repeatable**: false

## Place of publication

* **internal name**: place_of_publication (biblio-backend) or place (librecat)
* **type**: string
* **required**: false
* **repeatable**: false

## Publisher

* **internal name**: publisher
* **type**: string
* **required**: false
* **repeatable**: false

## Number of pages

* **internal name**: page_count
* **type**: string
* **required**: false
* **repeatable**: false

## Web of Science type

* **internal name**: wos_type
* **type**: string
* **required**: false
* **repeatable**: false

## Web of Science ID

* **internal name**: wos_type
* **type**: string
* **required**: false
* **repeatable**: false

## ISSN

* **internal name**: issn (biblio-backend) and publication_identifier.issn (librecat)
* **type**: array of strings
* **required**: false
* **repeatable**: true

## E-ISSN

* **internal name**: eissn (biblio-backend) and publication_identifier.eissn (librecat)
* **type**: array of strings
* **required**: false
* **repeatable**: true

## ISBN

* **internal name**: isbn (biblio-backend) and publication_identifier.isbn (librecat)
* **type**: array of strings
* **required**: false
* **repeatable**: true

## E-ISBN

* **internal name**: eisbn (biblio-backend) and publication_identifier.eisbn (librecat)
* **type**: array of strings
* **required**: false
* **repeatable**: true

## Research field

* **internal name**: research_field (biblio-backend) and subject (librecat)
* **type**: array of strings, each taken out of a fixed list of values
* **required**: false
* **repeatable**: true

## Keywords

* **internal name**: research_field (biblio-backend) and subject (librecat)
* **type**: array of strings
* **required**: false
* **repeatable**: true

##  Additional information

* **internal name**: additional_info
* **type**: string
* **required**: false
* **repeatable**: false