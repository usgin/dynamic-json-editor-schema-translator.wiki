## **API**

_**GET - /?docID**_

Editor request for a single document. If the record has been previously edited, data is retrieved from the editedRecord collection, other retrieved from the records collection.

* Parameter - docID string, primaryKey for record  

_***Response***_

Metadata Editor application for requested record

_**GET - /publish/faq**_

Request for help page

_**Response**_

Html/application

_**GET - /hasMdEdits?docID**_

Check if the document has been edited within DDH, if the record exists in the editedRecord collection.

* Parameter - docID string, primaryKey for record  

_**Response**_

json {"edited":"true"}

_**GET - /cintest?schema**_

Get a D3 json schema  
* Parameter - schema string, the filename of the requested schema  

_**Response**_

application/json

_**GET - /hasMdEdits?docID**_

Editor request for a single document
* Parameter - docID string, primaryKey for record  

_**Response**_

json {"edited":"true"}

_**GET - /getDiff?docID**_

Returns the metadataRecordLineageItems object from the editedRecords collection for a single record

* Parameter - docID string, primaryKey for record  

_**Response**_

application/json










