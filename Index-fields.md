Following fields are available in Phaidra's Solr index

Field name | Description
------------ | -------------
pid | the local part of the permanent identifier (eg: o:1)
owner | username of the owner
resourcetype | [type of object](#resource-types)
bib_roles_pers_(role code) | [personal roles](#role-codes)
bib_roles_corp_(role code) | [corporate roles](#role-codes)
dc_title | titles of the object
dc_title_(lang) | titles in available language variants
dc_description | descriptions of the object
dc_description_(lang) | descriptions in available language variants
dc_subject | subject (keyword, classification,...) of the object
dc_subject_(lang) | subject (keyword, classification,...) in available language variants
dc_language | languages of the object
dc_creator | roles mapped to Dublin Core as creator (consider using bib_roles_* instead)
dc_creator_(lang) | roles mapped to Dublin Core as creator in available language variants (eg 'University of Vienna', 'Universität Wien') (consider using bib_roles_* instead)
dc_contributor | roles mapped to Dublin Core as contributor (consider using bib_roles_* instead)
dc_contributor_(lang) | roles mapped to Dublin Core as contributor in available language variants (eg 'University of Vienna', 'Universität Wien') (consider using bib_roles_* instead)
dc_rights | rights statements
dc_rights_(lang) | rights statements in available language variants
dc_license | license of the object
dc_coverage | coverage statements
dc_coverage_(lang) | coverage statements in available language variants
dc_identifier | identifiers associated with the object
dc_date | dates associated with the object (provided by the user in metadata, eg 'published')
dc_format | format (could be size or mimetype)
dc_publisher | roles mapped to Dublin Core as publishers
dc_relation | relations
dc_type | type of object (consider using resourcetype instead)
haspart | contains collection members identifiers for collection objects
ispartof | contains array of collections the object is part of
created | date the object was created
tcreated | created date saved in a field type better suited for range queries
modified | date of the last modification
tmodified | modified date saved in a field type better suited for range queries
cmodel | object's content model
size | size in bytes
tsize | size saved in a field type better suited for range queries
latlon | latitude and longitude associated with the object
alt_formats | identifiers of objects representing alternate formats of the object (eg LaTex version of the PDF object)
alt_versions | identifiers of objects representing alternate versions of the object (eg Published version of the preprint)
bbox | bounding box assiciated with the object in the WKT/CQL ENVELOPE syntax.  (eg ENVELOPE(-10, 20, 15, 10) which is minX, maxX, maxY, minY)
bib_ir | "yes" for objects which are part of institutional repository (uscholar.univie.ac.at)
bib_edition | edition (used mainly for journal articles, eg 2)
bib_journal | journal name
bib_published | published date
bib_publisher | publisher name
bib_publisherlocation | publisher location
bib_volume | volume (used mainly for journal articles, eg 2)
uwm_roles_json | json with roles structured as in uwmetadata (consider using bib_roles_* instead)
datastreams | list of datastreams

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