# Validation rules for individual fields

## Title

* **internal name**: title
* **type**: string
* **required**: when status is public
* **repeatable**: false

## DOI

* **internal name**: doi
* **type**: string
* **required**: when status is public
* **repeatable**: false
* **notes**: field is not editable, but dataset is never manually created so field should/must be available anyway.

## URL

* **internal name**: url
* **type**: string
* **required**: false
* **repeatable**: false

## Publisher

* **internal name**: publisher
* **type**: string
* **required**: when status is public
* **repeatable**: false

##  Publication year

* **internal name**: year
* **type**: string. Format YYYY
* **required**: when status is public
* **repeatable**: false

## Data format 

* **internal name**: format
* **type**: string. Possible formats available for autocomplete (but not limited to)
* **required**: when status is public, i.e. at least one should be given
* **repeatable**: true

## Keywords

* **internal name**: keyword
* **type**: string
* **required**: false
* **repeatable**: true

## License

* **internal name**: license
* 
