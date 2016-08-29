Following fields are available in Phaidra's Solr index

Field name | Description
------------ | -------------
pid | the local part of the permanent identifier (eg: o:1)
owner | username of the owner
dc_title | titles of the object
dc_title_(lang) | titles in various languages (if available)
dc_description | descriptions of the object
dc_description_(lang) | descriptions in various languages (if available)
dc_language | languages of the object
resourcetype | [type of object](#resource-types)
bib_roles_pers_(role code) | [personal roles](#role-codes)
bib_roles_corp_(role code) | [corporate roles](#role-codes)
uwm_roles_json | json with roles structured as in uwmetadata
dc_creator | roles mapped to Dublin Core as creator
dc_contributor | roles mapped to Dublin Core as creator
dc_rights | rights statements
dc_license | license of the object
datastreams | list of datastreams
dc_date | dates associated with the object (provided by the user in metadata, eg 'published')
dc_format | format (could be size or mimetype)
created | date the object was created
tcreated | created date saved in a field type better suited for range queries
modified | date of the last modification
tmodified | modified date saved in a field type better suited for range queries
cmodel | object's content model
size | size in bytes
tsize | size saved in a field type better suited for range queries
latlon | latitude and longitude associated with the object

### Resource types
```javascript
   var resourcetypes = {
      image: "Image",
      book: "Book",
      journalarticle: "Journal article",
      text: "Text",
      collection: "Collection",
      video: "Viedo",
      other: "Other",
      dataset: "Dataset",
      map: "Map",
      interactiveresource: "Resource",
      sound: "Sound"
    };
```

### Role codes
```javascript
    var roles = {      
      "initiator": "Initiator",
      "evaluator": "Evaluator",  
      "technicalinspector": "Technical inspector",
      "textprocessor": "Textprocessor",
      "pedagogicexpert": "Pedagogic expert",
      "interpreter": "Interpreter",
      "digitiser": "Digitiser",
      "keeperoftheoriginal": "Keeper of the original",
      "adviser": "Adviser",
      "degreegrantor": "Degree grantor",
      "uploader": "Uploader",
      "dtc": "Data contributor",
      "aut": "Author",
      "pbl": "Publisher",  
      "edt": "Editor",
      "dsr": "Designer",
      "trl": "Translator",
      "exp": "Expert",
      "oth": "Other",
      "art": "Artist",
      "dnr": "Donor",
      "pht": "Photographer",
      "jud": "Judge",
      "prf": "Performer",
      "wde": "Wood engraver",
      "rce": "Recording engineer",
      "sce": "Scenarist",
      "ths": "Thesis advisor",
      "sds": "Sound designer",
      "lyr": "Lyricist",
      "ilu": "Illuminator",
      "eng": "Engineer",
      "cnd": "Conductor",
      "dto": "Dedicator",
      "opn": "Opponent",
      "cmp": "Composer",
      "ctg": "Cartographer",
      "dub": "Dubious author",
      "wam": "Writer of accompanying material",
      "arc": "Architect",
      "vdg": "Videographer",
      "scl": "Sculptor",
      "aus": "Screenwriter",
      "own": "Owner",
      "fmo": "Former owner",
      "mus": "Musician",
      "ive": "Interviewee",
      "ill": "Illustrator",
      "cng": "Cinematographer",
      "dte": "Dedicatee",
      "sad": "Scientific advisor",
      "mte": "Metal-engraver",
      "arr": "Arranger",
      "etr": "Etcher",
      "dis": "Dissertant",
      "prt": "Printer",
      "flm": "Film editor",
      "rev": "Reviewer",
      "pro": "Producer",
      "att": "Attributed name",
      "lbt": "Librettist",
      "ivr": "Interviewer",
      "egr": "Engraver",
      "msd": "Musical director",
      "ard": "Artistic director",
      "chr": "Choreographer",
      "com": "Compiler",
      "sng": "Singer",
      "act": "Actor",
      "adp": "Adapter"
    };
```