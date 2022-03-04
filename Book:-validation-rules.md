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