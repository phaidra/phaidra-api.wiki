```json
{
  "metadata": {
    "alerts": [],
    "mods": [
      {
        "ui_value": "AC04090285",
        "xmlname": "identifier",
        "input_type": "input_text",
        "label": "Identifier",
        "attributes": [
          {
            "ui_value": "ac-number",
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "typeURI",
            "input_type": "input_text",
            "label": "Type URI"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "invalid",
            "input_type": "select",
            "label": "Invalid"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "xmlname": "language",
        "input_type": "node",
        "label": "Language",
        "children": [
          {
            "ui_value": "ger",
            "xmlname": "languageTerm",
            "input_type": "input_text",
            "label": "Language term",
            "attributes": [
              {
                "ui_value": "code",
                "xmlname": "type",
                "input_type": "select",
                "label": "Type"
              },
              {
                "ui_value": "iso639-2b",
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "objectPart",
            "input_type": "input_text",
            "label": "Object part"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "usage",
            "input_type": "select",
            "label": "Usage"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "xmlname": "name",
        "input_type": "node",
        "label": "Name",
        "children": [
          {
            "ui_value": "Gustav",
            "xmlname": "namePart",
            "input_type": "input_text",
            "mandatory": 1,
            "label": "Name part",
            "attributes": [
              {
                "ui_value": "given",
                "xmlname": "type",
                "input_type": "select",
                "label": "Type"
              },
              {
                "xmlname": "xlink:href",
                "input_type": "input_text",
                "label": "Link"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "Freytag",
            "xmlname": "namePart",
            "input_type": "input_text",
            "mandatory": 1,
            "label": "Name part",
            "attributes": [
              {
                "ui_value": "family",
                "xmlname": "type",
                "input_type": "select",
                "label": "Type"
              },
              {
                "xmlname": "xlink:href",
                "input_type": "input_text",
                "label": "Link"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "xmlname": "role",
            "input_type": "node",
            "label": "Role",
            "children": [
              {
                "ui_value": "edt",
                "xmlname": "roleTerm",
                "input_type": "input_text",
                "label": "Role term",
                "mandatory": 1,
                "attributes": [
                  {
                    "ui_value": "code",
                    "xmlname": "type",
                    "input_type": "select",
                    "label": "Type"
                  },
                  {
                    "ui_value": "marcrelator",
                    "xmlname": "authority",
                    "input_type": "select",
                    "label": "Authority"
                  },
                  {
                    "xmlname": "authorityURI",
                    "input_type": "input_text",
                    "label": "Authority URI"
                  },
                  {
                    "xmlname": "valueURI",
                    "input_type": "input_text",
                    "label": "Value URI"
                  },
                  {
                    "xmlname": "lang",
                    "input_type": "input_text",
                    "label": "Language"
                  },
                  {
                    "xmlname": "script",
                    "input_type": "input_text",
                    "label": "Script"
                  },
                  {
                    "xmlname": "transliteration",
                    "input_type": "input_text",
                    "label": "Transliteration"
                  }
                ]
              }
            ]
          }
        ],
        "attributes": [
          {
            "ui_value": "http://d-nb.info/gnd/121309096",
            "xmlname": "valueURI",
            "input_type": "input_text",
            "label": "Value URI"
          },
          {
            "ui_value": "personal",
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "ui_value": "http://d-nb.info/gnd/",
            "xmlname": "authorityURI",
            "input_type": "input_text",
            "label": "Authority URI"
          },
          {
            "ui_value": "gnd",
            "xmlname": "authority",
            "input_type": "select",
            "label": "Authority"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "usage",
            "input_type": "select",
            "label": "Usage"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          },
          {
            "xmlname": "nameTitleGroup",
            "input_type": "input_text",
            "label": "Name title group"
          }
        ]
      },
      {
        "xmlname": "titleInfo",
        "input_type": "node",
        "label": "Title info",
        "children": [
          {
            "ui_value": "Karte der Dachstein-Gruppe",
            "xmlname": "title",
            "input_type": "input_text",
            "label": "Title",
            "mandatory": 1,
            "attributes": [
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "für Touristen",
            "xmlname": "subTitle",
            "input_type": "input_text",
            "label": "Subtitle",
            "attributes": [
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "xlink:href",
            "input_type": "input_text",
            "label": "Link"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "xmlname": "otherType",
            "input_type": "input_text",
            "label": "Other type"
          },
          {
            "xmlname": "authority",
            "input_type": "select",
            "label": "Authority"
          },
          {
            "xmlname": "authorityURI",
            "input_type": "input_text",
            "label": "Authority URI"
          },
          {
            "xmlname": "valueURI",
            "input_type": "input_text",
            "label": "Value URI"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "supplied",
            "input_type": "select",
            "label": "Supplied"
          },
          {
            "xmlname": "usage",
            "input_type": "select",
            "label": "Usage"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          },
          {
            "xmlname": "nameTitleGroup",
            "input_type": "input_text",
            "label": "Name title group"
          },
          {
            "xmlname": "altFormat",
            "input_type": "input_text",
            "label": "Alternative format"
          },
          {
            "xmlname": "altContent",
            "input_type": "input_text",
            "label": "Alternative content"
          }
        ]
      },
      {
        "xmlname": "relatedItem",
        "input_type": "node",
        "label": "Related item",
        "children": [
          {
            "xmlname": "titleInfo",
            "input_type": "node",
            "label": "Title info",
            "children": [
              {
                "ui_value": "Touristenkarten",
                "xmlname": "title",
                "input_type": "input_text",
                "label": "Title",
                "mandatory": 1,
                "attributes": [
                  {
                    "xmlname": "lang",
                    "input_type": "input_text",
                    "label": "Language"
                  },
                  {
                    "xmlname": "script",
                    "input_type": "input_text",
                    "label": "Script"
                  },
                  {
                    "xmlname": "transliteration",
                    "input_type": "input_text",
                    "label": "Transliteration"
                  }
                ]
              }
            ],
            "attributes": [
              {
                "xmlname": "xlink:href",
                "input_type": "input_text",
                "label": "Link"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              },
              {
                "xmlname": "type",
                "input_type": "select",
                "label": "Type"
              },
              {
                "xmlname": "otherType",
                "input_type": "input_text",
                "label": "Other type"
              },
              {
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "displayLabel",
                "input_type": "input_text",
                "label": "Display label"
              },
              {
                "xmlname": "supplied",
                "input_type": "select",
                "label": "Supplied"
              },
              {
                "xmlname": "usage",
                "input_type": "select",
                "label": "Usage"
              },
              {
                "xmlname": "altRepGroup",
                "input_type": "input_text",
                "label": "Alternative representation group"
              },
              {
                "xmlname": "nameTitleGroup",
                "input_type": "input_text",
                "label": "Name title group"
              },
              {
                "xmlname": "altFormat",
                "input_type": "input_text",
                "label": "Alternative format"
              },
              {
                "xmlname": "altContent",
                "input_type": "input_text",
                "label": "Alternative content"
              }
            ]
          }
        ],
        "attributes": [
          {
            "ui_value": "series",
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "xmlname": "xlink:href",
            "input_type": "input_text",
            "label": "Link"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          }
        ]
      },
      {
        "ui_value": "Deutschland, Österreich, Schweiz <Geographie>",
        "xmlname": "classification",
        "input_type": "input_text",
        "label": "Classification",
        "attributes": [
          {
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/classification/cls_10/1065197",
            "xmlname": "valueURI",
            "input_type": "input_text",
            "label": "Value URI"
          },
          {
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/classification/",
            "xmlname": "authorityURI",
            "input_type": "input_text",
            "label": "Authority URI"
          },
          {
            "ui_value": "bkl",
            "xmlname": "authority",
            "input_type": "select",
            "label": "Authority"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "edition",
            "input_type": "input_text",
            "label": "Edition"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "usage",
            "input_type": "select",
            "label": "Usage"
          },
          {
            "xmlname": "generator",
            "input_type": "input_text",
            "label": "Generator"
          }
        ]
      },
      {
        "xmlname": "subject",
        "input_type": "node",
        "label": "Subject",
        "children": [
          {
            "ui_value": "Dachstein",
            "xmlname": "geographic",
            "input_type": "input_text",
            "label": "Geographic",
            "attributes": [
              {
                "ui_value": "http://d-nb.info/gnd/4010858-2",
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "ui_value": "http://d-nb.info/gnd/",
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "ui_value": "gnd",
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "Karte",
            "xmlname": "topic",
            "input_type": "input_text",
            "label": "Topic",
            "attributes": [
              {
                "ui_value": "gnd",
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "xlink:href",
            "input_type": "input_text",
            "label": "Link"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "authority",
            "input_type": "select",
            "label": "Authority"
          },
          {
            "xmlname": "authorityURI",
            "input_type": "input_text",
            "label": "Authority URI"
          },
          {
            "xmlname": "valueURI",
            "input_type": "input_text",
            "label": "Value URI"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "usage",
            "input_type": "select",
            "label": "Usage"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "xmlname": "originInfo",
        "input_type": "node",
        "label": "Origin info",
        "children": [
          {
            "ui_value": "1931",
            "xmlname": "dateIssued",
            "input_type": "input_datetime",
            "label": "Date issued",
            "attributes": [
              {
                "ui_value": "yes",
                "xmlname": "keyDate",
                "input_type": "select",
                "label": "Key date"
              },
              {
                "ui_value": "w3cdtf",
                "xmlname": "encoding",
                "input_type": "select",
                "label": "Encoding"
              },
              {
                "xmlname": "point",
                "input_type": "select",
                "label": "Point"
              },
              {
                "xmlname": "qualifier",
                "input_type": "select",
                "label": "Qualifier"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "xmlname": "place",
            "input_type": "node",
            "label": "Place",
            "children": [
              {
                "ui_value": "Wien",
                "xmlname": "placeTerm",
                "input_type": "input_text",
                "label": "Place term",
                "attributes": [
                  {
                    "ui_value": "text",
                    "xmlname": "type",
                    "input_type": "select",
                    "label": "Type"
                  },
                  {
                    "xmlname": "lang",
                    "input_type": "input_text",
                    "label": "Language"
                  },
                  {
                    "xmlname": "script",
                    "input_type": "input_text",
                    "label": "Script"
                  },
                  {
                    "xmlname": "transliteration",
                    "input_type": "input_text",
                    "label": "Transliteration"
                  },
                  {
                    "xmlname": "authority",
                    "input_type": "select",
                    "label": "Authority"
                  },
                  {
                    "xmlname": "authorityURI",
                    "input_type": "input_text",
                    "label": "Authority URI"
                  },
                  {
                    "xmlname": "valueURI",
                    "input_type": "input_text",
                    "label": "Value URI"
                  }
                ]
              }
            ],
            "attributes": [
              {
                "xmlname": "supplied",
                "input_type": "select",
                "label": "Supplied"
              }
            ]
          },
          {
            "ui_value": "G. Freytag & Berndt",
            "xmlname": "publisher",
            "input_type": "input_text",
            "label": "Publisher",
            "attributes": [
              {
                "xmlname": "supplied",
                "input_type": "select",
                "label": "Supplied"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          },
          {
            "xmlname": "eventType",
            "input_type": "select",
            "label": "Event type"
          }
        ]
      },
      {
        "xmlname": "physicalDescription",
        "input_type": "node",
        "label": "Physical description",
        "children": [
          {
            "ui_value": "1 Kt.",
            "xmlname": "extent",
            "input_type": "input_text",
            "label": "Extent",
            "attributes": [
              {
                "xmlname": "supplied",
                "input_type": "select",
                "label": "Supplied"
              },
              {
                "xmlname": "unit",
                "input_type": "input_text",
                "label": "Unit"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "mehrfarb.",
            "xmlname": "form",
            "input_type": "input_text",
            "label": "Form",
            "attributes": [
              {
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "type",
                "input_type": "select",
                "label": "Type"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "58 x 55 cm",
            "xmlname": "extent",
            "input_type": "input_text",
            "label": "Extent",
            "attributes": [
              {
                "xmlname": "supplied",
                "input_type": "select",
                "label": "Supplied"
              },
              {
                "xmlname": "unit",
                "input_type": "input_text",
                "label": "Unit"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "xmlname": "recordInfo",
        "input_type": "node",
        "label": "Record info",
        "children": [
          {
            "ui_value": "Universitätsbibliothek Wien",
            "xmlname": "recordContentSource",
            "input_type": "input_text",
            "label": "Record content source",
            "attributes": [
              {
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "ui_value": "Maschinell erzeugt",
            "xmlname": "recordOrigin",
            "input_type": "input_text",
            "label": "Record origin",
            "attributes": [
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          },
          {
            "xmlname": "languageOfCataloging",
            "input_type": "node",
            "label": "Language of cataloging",
            "children": [
              {
                "ui_value": "ger",
                "xmlname": "languageTerm",
                "input_type": "input_text",
                "label": "Language term",
                "attributes": [
                  {
                    "ui_value": "code",
                    "xmlname": "type",
                    "input_type": "select",
                    "label": "Type"
                  },
                  {
                    "ui_value": "iso639-2b",
                    "xmlname": "authority",
                    "input_type": "select",
                    "label": "Authority"
                  },
                  {
                    "xmlname": "authorityURI",
                    "input_type": "input_text",
                    "label": "Authority URI"
                  },
                  {
                    "xmlname": "valueURI",
                    "input_type": "input_text",
                    "label": "Value URI"
                  },
                  {
                    "xmlname": "lang",
                    "input_type": "input_text",
                    "label": "Language"
                  },
                  {
                    "xmlname": "script",
                    "input_type": "input_text",
                    "label": "Script"
                  },
                  {
                    "xmlname": "transliteration",
                    "input_type": "input_text",
                    "label": "Transliteration"
                  }
                ]
              }
            ],
            "attributes": [
              {
                "xmlname": "objectPart",
                "input_type": "input_text",
                "label": "Object part"
              },
              {
                "xmlname": "altRepGroup",
                "input_type": "input_text",
                "label": "Alternative representation group"
              },
              {
                "xmlname": "usage",
                "input_type": "select",
                "label": "Usage"
              },
              {
                "xmlname": "displayLabel",
                "input_type": "input_text",
                "label": "Display label"
              }
            ]
          },
          {
            "ui_value": "rakwb",
            "xmlname": "descriptionStandard",
            "input_type": "select",
            "label": "Description standard",
            "attributes": [
              {
                "xmlname": "authority",
                "input_type": "select",
                "label": "Authority"
              },
              {
                "xmlname": "authorityURI",
                "input_type": "input_text",
                "label": "Authority URI"
              },
              {
                "xmlname": "valueURI",
                "input_type": "input_text",
                "label": "Value URI"
              },
              {
                "xmlname": "lang",
                "input_type": "input_text",
                "label": "Language"
              },
              {
                "xmlname": "script",
                "input_type": "input_text",
                "label": "Script"
              },
              {
                "xmlname": "transliteration",
                "input_type": "input_text",
                "label": "Transliteration"
              }
            ]
          }
        ],
        "attributes": [
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "ui_value": "Bestand der Kartensammlung der Fachbereichsbibliothek Geographie und Regionalforschung, Universität Wien",
        "xmlname": "note",
        "input_type": "input_text",
        "label": "Note",
        "attributes": [
          {
            "ui_value": "statement of responsibility",
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "xmlname": "xlink:href",
            "input_type": "input_text",
            "label": "Link"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "typeURI",
            "input_type": "input_text",
            "label": "Type URI"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          }
        ]
      },
      {
        "extensible": 1,
        "ui_value": "http://creativecommons.org/publicdomain/mark/1.0/",
        "xmlname": "accessCondition",
        "input_type": "input_text",
        "label": "Access condition",
        "attributes": [
          {
            "ui_value": "use and reproduction",
            "xmlname": "type",
            "input_type": "select",
            "label": "Type"
          },
          {
            "xmlname": "xlink:href",
            "input_type": "input_text",
            "label": "Link"
          },
          {
            "xmlname": "lang",
            "input_type": "input_text",
            "label": "Language"
          },
          {
            "xmlname": "script",
            "input_type": "input_text",
            "label": "Script"
          },
          {
            "xmlname": "transliteration",
            "input_type": "input_text",
            "label": "Transliteration"
          },
          {
            "xmlname": "displayLabel",
            "input_type": "input_text",
            "label": "Display label"
          },
          {
            "xmlname": "altRepGroup",
            "input_type": "input_text",
            "label": "Alternative representation group"
          },
          {
            "xmlname": "altFormat",
            "input_type": "input_text",
            "label": "Alternative format"
          },
          {
            "xmlname": "altContent",
            "input_type": "input_text",
            "label": "Alternative content"
          }
        ]
      }
    ],
    "status": 200
  }
}
```