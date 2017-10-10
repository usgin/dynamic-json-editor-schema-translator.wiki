## **API**

_**GET - /?docID**_

Editor request for a single document. If the record has been previously edited, data is retrieved from the editedRecord collection, other retrieved from the records collection.

* Parameter - docID string, primaryKey for record  

_***Response***_

Html/application - Metadata Editor application for requested record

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


_**GET - /getDiff?docID**_

Returns the metadataRecordLineageItems object from the editedRecords collection for a single record

* Parameter - docID string, primaryKey for record  

_**Response**_

application/json


_**GET - /url_status?url**_

Use the npm urlToCheck library to perform quick header response to verify if link is active. 

* Parameter - url string

_**Response**_

application/json 
true/false


_**GET - /url_header?url**_

Use the standard http request/response to retrieve link and return page info

* Parameter - url string 

_**Response**_

application/json 

{"statusCode":200,
 "content-type":"text/html; charset=ISO-8859-1",
 "request":{"uri":
 {"protocol":"http:",
  "slashes":true,
  "auth":null,
  "host":"www.google.com",
  "port":80,
  "hostname":"www.google.com",
  "hash":null,
  "search":null,"query":null,"pathname":"/","path":"/",
  "href":"http://www.google.com/"},
  "method":"GET","headers":{"referer":"http://google.com/"}}}












