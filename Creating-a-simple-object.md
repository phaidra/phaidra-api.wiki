> Example for phaidra-sandbox.univie.ac.at, and for an picture object. Replace: 
> * the URL of your instance. 
> * the pid 
> * credentials
> * picture/create to eg document/create. Possibilities are: 
>  * picture (cmodel:Picture)
>  * document (cmodel:PDFDocument)
>  * video (cmodel:Video)
>  * audio (cmodel:Audio)

## In 1 step

POST https://services.phaidra-sandbox.univie.ac.at/api/picture/create

| Param | Value |
| ----- | ----- |
| file | [upload file via "multipart/form-data"] |
| metadata | See [example](https://github.com/phaidra/phaidra-api/wiki/UWMetadata-example) or [Documentation](https://github.com/phaidra/phaidra-api/wiki/Documentation) for the uwmetadata.json structure |

Optional parameter: mimetype (if not provided, heuristics is used on server side).

Request example:
```bash
curl -X POST -u username:password -F "file=@picture.jpg" -F "metadata=@metadata.json" https://services.phaidra-sandbox.univie.ac.at/api/picture/create
```

Response example:
```json
{"alerts":[],"pid":"o:1","status":200}
```

## In 4 steps

#### 1) Create empty inactive object

POST https://services.phaidra-sandbox.univie.ac.at/api/object/create/:cmodel

Request example:
```bash
 curl -X POST -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/create/cmodel%3APicture
```

Response example:
```json
{"alerts":[],"pid":"o:1","status":200}
```

#### 2) Add data (OCTETS datastream)

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/data

| Param | Value |
| ----- | ----- |
| mimetype | [mimetype] |
| file | [upload file via "multipart/form-data"] |

```bash
curl -X PUT -u username:password -F "mimetype=image/tif" -F "file=@data.tif" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/data
```
Response example:
```json
{"alerts":[],"status":200}
```

#### 3) Add metadata (UWMETADATA datastream)

POST https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/uwmetadata

See [Documentation](https://github.com/phaidra/phaidra-api/wiki/Documentation) for the uwmetadata.json structure.

Request example:
```bash
curl -X POST -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/uwmetadata --data @uwmetadata.json
```

Response example:
```json
{"alerts":[],"status":200}
```

#### 4) Activate object

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/modify

| Param | Value |
| ----- | ----- |
| state | A |

Request example:
```bash
curl -X PUT -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/modify -F 'state=A'
```

## In 7 steps (not recommended)

#### 1) Create empty inactive object

POST https://services.phaidra-sandbox.univie.ac.at/api/object/create

Request example:
```bash
 curl -X POST -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/create
```

Response example:
```json
{"alerts":[],"pid":"o:1","status":200}
```

#### 2) Define content model

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/relationship

| Param | Value |
| ---------- | ----- |
| predicate | info:fedora/fedora-system:def/model#hasModel |
| object | `info:fedora/cmodel:Picture` (model depends on the type of object you want to create) |


Request example:
```bash
curl -X PUT -u username:password -F "predicate=info:fedora/fedora-system:def/model#hasModel" -F "object=info:fedora/cmodel:Picture" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/relationship
```

Response example:
```json
{"alerts":[],"status":200}
```

#### 3) Add oai item id

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/relationship

| Param | Value |
| ----- | ----- |
| predicate | http://www.openarchives.org/OAI/2.0/itemID |
| object | `oai:phaidra-sandbox.univie.ac.at:o:1` |

Request example:
```bash
curl -X PUT -u username:password -F "predicate=http://www.openarchives.org/OAI/2.0/itemID" -F "object=oai:phaidra-sandbox.univie.ac.at:o:1" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/relationship
```

Response example:
```json
{"alerts":[],"status":200}
```

#### 4) Add THUMBNAIL datastream

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/datastream/THUMBNAIL

| Param | Value |
| ----- | ----- |
| mimetype | image/png |
| location | http://phaidra-sandbox.univie.ac.at/preview/o:1 |
| controlgroup | E |

Request example:
```bash
curl -X PUT -u username:password -F "mimetype=image/png" -F "location=http://phaidra-sandbox.univie.ac.at/preview/o:1" -F "controlgroup=E" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/datastream/THUMBNAIL
```

Response example:
```json
{"alerts":[],"status":200}
```

#### 4) Add STYLESHEET datastream

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/datastream/STYLESHEET

| Param | Value |
| ----- | ----- |
| mimetype | text/xml |
| location | http://static.phaidra-sandbox.univie.ac.at/stylesheets/externalview.xsl |
| controlgroup | E |

Request example:
```bash
curl -X PUT -u username:password -F "mimetype=text/xml" -F "location=http://static.phaidra-sandbox.univie.ac.at/stylesheets/externalview.xsl" -F "controlgroup=E" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/datastream/STYLESHEET
```

Response example:
```json
{"alerts":[],"status":200}
```

#### 5) Add data (OCTETS datastream)

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/data

| Param | Value |
| ----- | ----- |
| mimetype | [mimetype] |
| file | [upload file via "multipart/form-data"] |

```bash
curl -X PUT -u username:password -F "mimetype=image/tif" -F "file=@data.tif" https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/data
```
Response example:
```json
{"alerts":[],"status":200}
```

#### 6) Add metadata (UWMETADATA datastream)

POST https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/uwmetadata

See [Documentation](https://github.com/phaidra/phaidra-api/wiki/Documentation) for the uwmetadata.json structure.

Request example:
```bash
curl -X POST -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/uwmetadata --data @uwmetadata.json
```

Response example:
```json
{"alerts":[],"status":200}
```
#### 7) Activate object

PUT https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/modify

| Param | Value |
| ----- | ----- |
| state | A |

Request example:
```bash
curl -X PUT -u username:password https://services.phaidra-sandbox.univie.ac.at/api/object/o:1/modify -F 'state=A'
```

Response example:
```json
{"alerts":[],"status":200}
```