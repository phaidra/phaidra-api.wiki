> Example for phaidra-sandbox.univie.ac.at, and for an picture object. Replace: 
> * the URL of your instance. 
> * credentials
> * picture/create to eg document/create. Possibilities are: 
>  * picture (cmodel:Picture)
>  * document (cmodel:PDFDocument)
>  * video (cmodel:Video)
>  * audio (cmodel:Audio)
>  * collection (cmodel:Collection)

POST https://services.phaidra-sandbox.univie.ac.at/api/picture/create

| Param | Value |
| ----- | ----- |
| file | [upload file via "multipart/form-data"] |
| metadata | See [example](../wiki/Uwmetadata-minimum-for-upload) for the uwmetadata.json structure |

Optional parameter: mimetype (if not provided, heuristics is used on server side).

Request example:
```bash
curl -X POST -u username:password -F "file=@picture.jpg" -F metadata=@metadata.json https://services.phaidra-sandbox.univie.ac.at/api/picture/create
```

Response example:
```json
{"alerts":[],"pid":"o:1","status":200}
```
