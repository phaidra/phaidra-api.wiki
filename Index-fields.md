Following fields are available in Phaidra's Solr index

Field name | Description
------------ | -------------
dc_title | Primary title of the object
dc_title_(lang) | Titles in various languages (if available)
dc_description | Primary description of the object
dc_description_(lang) | Descriptions in various languages (if available)
resourcetype | [Type of object](#resource-types)
bib_roles_pers_(role code) | [Personal roles](#role-codes)
bib_roles_corp_(role code) | [Corporate roles](#role-codes)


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