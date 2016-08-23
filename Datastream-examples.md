* [UWMetadata](#uwmetadata)
 * [The minimum for upload](#uwmetadata-example-1)
 * [Article metadata](#uwmetadata-example-2)
 * [Resolved output](#uwmetadata-example-3)
 * [XML output](#uwmetadata-example-4)
* [Mods](#mods)
 * [Map metadata](#mods-example-1)
 * [XML format](#mods-example-2)
* [Dc](#dc)
* [Oai-dc](#oai-dc)
* [Geo](#geo)
* [Rights](#rights)
* [Techinfo](#techinfo)


## Uwmetadata

See the [tree json](https://github.com/phaidra/phaidra-api/blob/master/public/uwmetadata/tree.json) for the full tree.

### Uwmetadata example 1

A structure with the minimum information needed for an upload.

```json
{
  "metadata": {
    "uwmetadata": [
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "general",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "title",
            "ui_value": "test API Upload - mit Umlauten",
            "value_lang": "de",
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "language",
            "ui_value": "de",
            "datatype": "Language"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "description",
            "ui_value": "Das ist ein Text mit Umlauten. ä, ö und ü",
            "value_lang": "de",
            "datatype": "LangString"
          }
        ]
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "lifecycle",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "data_order": "0",
            "ordered": 1,
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "role",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "data_order": "0",
                "ordered": 1,
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "xmlname": "firstname",
                    "ui_value": "Brenda",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "xmlname": "lastname",
                    "ui_value": "Walsh",
                    "datatype": "CharacterString"
                  }
                ]
              }
            ]
          }
        ]
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "rights",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "license",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_21/1",
            "datatype": "License"
          }
        ]
      }
    ]
  }
}
```

### Uwmetadata Example 2

Metadata of an article, basic mode.

```json
{
  "metadata": {
    "uwmetadata": [
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "general",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "o:454073",
            "xmlname": "identifier",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Tolerance and reward equity predict cooperation in ravens (Corvus corax)",
            "xmlname": "title",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "en",
            "xmlname": "language",
            "input_type": "select",
            "datatype": "Language"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Cooperative decision rules have so far been shown experimentally mainly in mammal species that have variable and complex social networks. However, these traits should not necessarily be restricted to mammals. Therefore, we tested cooperative problem solving in ravens. We showed that, without training, nine ravens spontaneously cooperated in a loose-string task. Corroborating findings in several species, ravensâ cooperative success increased with increasing inter-individual tolerance levels. Importantly, we found this in both a forced dyadic setting, and in a group setting where individuals had an open choice to cooperate with whomever. The ravens, moreover, also paid attention to the resulting reward distribution and ceased cooperation when being cheated upon. Nevertheless, the ravens did not seem to pay attention to the behavior of their partners while cooperating, and future research should reveal whether this is task specific or a general pattern. Given their natural propensity to cooperate and the results we present here, we consider ravens as an interesting model species to study the evolution of, and the mechanisms underlying cooperation.",
            "xmlname": "description",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Animal behaviour",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Behavioural ecology",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Social evolution",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "yes",
            "xmlname": "irdata",
            "input_type": "select",
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "xmlname": "identifiers",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_31/1552099",
                "xmlname": "resource",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "10.1038/srep15021",
                "xmlname": "identifier",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "xmlname": "identifiers",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_31/1552101",
                "xmlname": "resource",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "2045-2322",
                "xmlname": "identifier",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "lifecycle",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "2016-08-23T11:53:04.000Z",
            "xmlname": "upload_date",
            "input_type": "input_text",
            "datatype": "DateTime"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_2/44",
            "xmlname": "status",
            "input_type": "select",
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "yes",
            "xmlname": "peer_reviewed",
            "input_type": "select",
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Jorg J. M.",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Massen",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "0",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Caroline",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Ritter",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "1",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Thomas",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Bugnyar",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "2",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/1557146",
                "xmlname": "role",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Institutional",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Repository",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "3",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/47",
                "xmlname": "role",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Nature Publishing Group",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "4",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_38/1556250",
            "xmlname": "infoeurepoversion",
            "input_type": "select",
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_40/1557088",
            "xmlname": "metadataqualitycheck",
            "input_type": "select",
            "datatype": "Vocabulary"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "technical",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "application/pdf",
            "xmlname": "format",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "650007",
            "xmlname": "size",
            "input_type": "input_text",
            "datatype": "FileSize"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "rights",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "no",
            "xmlname": "cost",
            "input_type": "select",
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "yes",
            "xmlname": "copyright",
            "input_type": "select",
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_21/16",
            "xmlname": "license",
            "input_type": "select",
            "datatype": "License"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_36/1556227",
            "xmlname": "infoeurepoaccess",
            "input_type": "select",
            "datatype": "Vocabulary"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "classification",
        "input_type": "node",
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "organization",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_17/1552253",
            "xmlname": "hoschtyp",
            "input_type": "select",
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
        "xmlname": "histkult",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
            "xmlname": "reference_number",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0/voc_25/1557094",
                "xmlname": "reference",
                "input_type": "select",
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
                "ui_value": "M1351-B17",
                "xmlname": "number",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
        "xmlname": "digitalbook",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "Scientific Reports",
            "xmlname": "name_magazine",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "5",
            "xmlname": "volume",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "15021",
            "xmlname": "from_page",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "2015",
            "xmlname": "releaseyear",
            "input_type": "input_text",
            "datatype": "DateTime"
          }
        ],
        "datatype": "Node"
      }
    ]
  }
}
```

### Uwmetadata example 3

Metadata of an article, resolved mode.

```json
{
  "metadata": {
    "uwmetadata": [
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "general",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "o:454073",
            "xmlname": "identifier",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Tolerance and reward equity predict cooperation in ravens (Corvus corax)",
            "xmlname": "title",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "en",
            "xmlname": "language",
            "input_type": "select",
            "datatype": "Language"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Cooperative decision rules have so far been shown experimentally mainly in mammal species that have variable and complex social networks. However, these traits should not necessarily be restricted to mammals. Therefore, we tested cooperative problem solving in ravens. We showed that, without training, nine ravens spontaneously cooperated in a loose-string task. Corroborating findings in several species, ravensâ cooperative success increased with increasing inter-individual tolerance levels. Importantly, we found this in both a forced dyadic setting, and in a group setting where individuals had an open choice to cooperate with whomever. The ravens, moreover, also paid attention to the resulting reward distribution and ceased cooperation when being cheated upon. Nevertheless, the ravens did not seem to pay attention to the behavior of their partners while cooperating, and future research should reveal whether this is task specific or a general pattern. Given their natural propensity to cooperate and the results we present here, we consider ravens as an interesting model species to study the evolution of, and the mechanisms underlying cooperation.",
            "xmlname": "description",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Animal behaviour",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Behavioural ecology",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "Social evolution",
            "xmlname": "keyword",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "yes",
            "xmlname": "irdata",
            "input_type": "select",
            "labels": {
              "en": "Yes",
              "it": "SÃ¬",
              "de": "Ja"
            },
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "xmlname": "identifiers",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_31/1552099",
                "xmlname": "resource",
                "input_type": "select",
                "labels": {
                  "en": "DOI",
                  "it": "DOI",
                  "de": "DOI",
                  "sr": "DOI"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "10.1038/srep15021",
                "xmlname": "identifier",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "xmlname": "identifiers",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_31/1552101",
                "xmlname": "resource",
                "input_type": "select",
                "labels": {
                  "en": "ISSN",
                  "it": "ISSN",
                  "de": "ISSN",
                  "sr": "ISSN"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
                "ui_value": "2045-2322",
                "xmlname": "identifier",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "lifecycle",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "2016-08-23T11:53:04.000Z",
            "xmlname": "upload_date",
            "input_type": "input_text",
            "datatype": "DateTime"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_2/44",
            "xmlname": "status",
            "input_type": "select",
            "labels": {
              "en": "Complete",
              "it": "Completo",
              "de": "Fertig",
              "sr": "kompletno"
            },
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "yes",
            "xmlname": "peer_reviewed",
            "input_type": "select",
            "labels": {
              "en": "Yes",
              "it": "SÃ¬",
              "de": "Ja"
            },
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "labels": {
                  "en": "Author of the digital object",
                  "it": "Autore dell'oggetto digitale",
                  "de": "AutorIn des digitalen Objekts",
                  "sr": "autor digitalnog objekta"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Jorg J. M.",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Massen",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "0",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "labels": {
                  "en": "Author of the digital object",
                  "de": "AutorIn des digitalen Objekts",
                  "it": "Autore dell'oggetto digitale",
                  "sr": "autor digitalnog objekta"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Caroline",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Ritter",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "1",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/46",
                "xmlname": "role",
                "input_type": "select",
                "labels": {
                  "en": "Author of the digital object",
                  "de": "AutorIn des digitalen Objekts",
                  "it": "Autore dell'oggetto digitale",
                  "sr": "autor digitalnog objekta"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Thomas",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Bugnyar",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "761",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "1",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "2",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/1557146",
                "xmlname": "role",
                "input_type": "select",
                "labels": {
                  "en": "Uploader",
                  "it": "Uploader",
                  "de": "Uploader",
                  "sr": "Uploader"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Institutional",
                    "xmlname": "firstname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Repository",
                    "xmlname": "lastname",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "3",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "xmlname": "contribute",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_3/47",
                "xmlname": "role",
                "input_type": "select",
                "labels": {
                  "en": "Publisher",
                  "it": "Editore",
                  "de": "HerausgeberIn",
                  "sr": "izdava?"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
                "xmlname": "entity",
                "input_type": "node",
                "children": [
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "Nature Publishing Group",
                    "xmlname": "institution",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  },
                  {
                    "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity",
                    "ui_value": "institution",
                    "xmlname": "type",
                    "input_type": "input_text",
                    "datatype": "CharacterString"
                  }
                ],
                "attributes": [
                  {
                    "ui_value": "0",
                    "xmlname": "data_order",
                    "input_type": "input_text"
                  }
                ],
                "datatype": "Node"
              }
            ],
            "attributes": [
              {
                "ui_value": "4",
                "xmlname": "data_order",
                "input_type": "input_text"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_38/1556250",
            "xmlname": "infoeurepoversion",
            "input_type": "select",
            "labels": {
              "en": "publishedVersion",
              "it": "publishedVersion",
              "de": "publishedVersion",
              "sr": "publishedVersion"
            },
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_40/1557088",
            "xmlname": "metadataqualitycheck",
            "input_type": "select",
            "labels": {
              "en": "ok",
              "it": "ok",
              "de": "ok",
              "sr": "ok"
            },
            "datatype": "Vocabulary"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "technical",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "application/pdf",
            "xmlname": "format",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "650007",
            "xmlname": "size",
            "input_type": "input_text",
            "datatype": "FileSize"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "rights",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "no",
            "xmlname": "cost",
            "input_type": "select",
            "labels": {
              "en": "No",
              "it": "No",
              "de": "Nein"
            },
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "yes",
            "xmlname": "copyright",
            "input_type": "select",
            "labels": {
              "en": "Yes",
              "it": "SÃ¬",
              "de": "Ja"
            },
            "datatype": "Boolean"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/voc_21/16",
            "xmlname": "license",
            "input_type": "select",
            "labels": {
              "en": "CC BY 4.0 International",
              "de": "CC BY 4.0 International"
            },
            "datatype": "License"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/extended/V1.0/voc_36/1556227",
            "xmlname": "infoeurepoaccess",
            "input_type": "select",
            "labels": {
              "en": "openAccess",
              "it": "openAccess",
              "de": "openAccess",
              "sr": "openAccess"
            },
            "datatype": "Vocabulary"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "classification",
        "input_type": "node",
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0",
        "xmlname": "organization",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_17/1552253",
            "xmlname": "hoschtyp",
            "input_type": "select",
            "labels": {
              "en": "Article",
              "it": "Articolo",
              "de": "Artikel in Zeitschrift"
            },
            "datatype": "Vocabulary"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "labels": {
                  "en": "Faculty of Life Sciences",
                  "de": "Fakultat fur Lebenswissenschaften"
                },
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "labels": {
                  "en": "Department of Cognitive Biology",
                  "de": "Department fur Kognitionsbiologie"
                },
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "labels": {
                  "en": "Faculty of Life Sciences",
                  "de": "Fakultat fur Lebenswissenschaften"
                },
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "labels": {
                  "en": "Department of Cognitive Biology",
                  "de": "Department fur Kognitionsbiologie"
                },
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
            "xmlname": "orgassignment",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_faculty/A50",
                "xmlname": "faculty",
                "input_type": "select",
                "labels": {
                  "en": "Faculty of Life Sciences",
                  "de": "Fakultat fur Lebenswissenschaften"
                },
                "datatype": "Faculty"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization/voc_department/A761",
                "xmlname": "department",
                "input_type": "select",
                "labels": {
                  "en": "Department of Cognitive Biology",
                  "de": "Department fur Kognitionsbiologie"
                },
                "datatype": "Department"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
        "xmlname": "histkult",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
            "xmlname": "reference_number",
            "input_type": "node",
            "children": [
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
                "ui_value": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0/voc_25/1557094",
                "xmlname": "reference",
                "input_type": "select",
                "labels": {
                  "en": "Grant Number: Austrian Science Fund (FWF)",
                  "it": "Grant Number: Austrian Science Fund (FWF)",
                  "de": "Förderungsnummer: Fonds zur Förderung der wissenschaftlichen Forschung (FWF)",
                  "sr": "Grant Number: Austrian Science Fund (FWF)"
                },
                "datatype": "Vocabulary"
              },
              {
                "xmlns": "http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0",
                "ui_value": "M1351-B17",
                "xmlname": "number",
                "input_type": "input_text",
                "datatype": "CharacterString"
              }
            ],
            "datatype": "Node"
          }
        ],
        "datatype": "Node"
      },
      {
        "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
        "xmlname": "digitalbook",
        "input_type": "node",
        "children": [
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "Scientific Reports",
            "xmlname": "name_magazine",
            "input_type": "input_text",
            "attributes": [
              {
                "ui_value": "en",
                "xmlname": "lang",
                "input_type": "select"
              }
            ],
            "datatype": "LangString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "5",
            "xmlname": "volume",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "15021",
            "xmlname": "from_page",
            "input_type": "input_text",
            "datatype": "CharacterString"
          },
          {
            "xmlns": "http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0",
            "ui_value": "2015",
            "xmlname": "releaseyear",
            "input_type": "input_text",
            "datatype": "DateTime"
          }
        ],
        "datatype": "Node"
      }
    ]
  }
}
```

### Uwmetadata example 4

XML format

```xml
<ns0:uwmetadata xmlns:ns0="http://phaidra.univie.ac.at/XML/metadata/V1.0" xmlns:ns1="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0" xmlns:ns10="http://phaidra.univie.ac.at/XML/metadata/provenience/V1.0" xmlns:ns11="http://phaidra.univie.ac.at/XML/metadata/provenience/V1.0/entity" xmlns:ns12="http://phaidra.univie.ac.at/XML/metadata/digitalbook/V1.0" xmlns:ns13="http://phaidra.univie.ac.at/XML/metadata/etheses/V1.0" xmlns:ns2="http://phaidra.univie.ac.at/XML/metadata/extended/V1.0" xmlns:ns3="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/entity" xmlns:ns4="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/requirement" xmlns:ns5="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/educational" xmlns:ns6="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/annotation" xmlns:ns7="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/classification" xmlns:ns8="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/organization" xmlns:ns9="http://phaidra.univie.ac.at/XML/metadata/histkult/V1.0">
    <ns1:general>
        <ns1:identifier>o:454073</ns1:identifier>
        <ns1:title language="en">Tolerance and reward equity predict cooperation in ravens (Corvus corax)</ns1:title>
        <ns1:language>en</ns1:language>
        <ns1:description language="en">Cooperative decision rules have so far been shown experimentally mainly in mammal species that have variable and complex social networks. However, these traits should not necessarily be restricted to mammals. Therefore, we tested cooperative problem solving in ravens. We showed that, without training, nine ravens spontaneously cooperated in a loose-string task. Corroborating findings in several species, ravens’ cooperative success increased with increasing inter-individual tolerance levels. Importantly, we found this in both a forced dyadic setting, and in a group setting where individuals had an open choice to cooperate with whomever. The ravens, moreover, also paid attention to the resulting reward distribution and ceased cooperation when being cheated upon. Nevertheless, the ravens did not seem to pay attention to the behavior of their partners while cooperating, and future research should reveal whether this is task specific or a general pattern. Given their natural propensity to cooperate and the results we present here, we consider ravens as an interesting model species to study the evolution of, and the mechanisms underlying cooperation.</ns1:description>
        <ns1:keyword language="en">Animal behaviour</ns1:keyword>
        <ns1:keyword language="en">Behavioural ecology</ns1:keyword>
        <ns1:keyword language="en">Social evolution</ns1:keyword>
        <ns2:irdata>yes</ns2:irdata>
        <ns2:identifiers>
            <ns2:resource>1552099</ns2:resource>
            <ns2:identifier>10.1038/srep15021</ns2:identifier>
        </ns2:identifiers>
        <ns2:identifiers>
            <ns2:resource>1552101</ns2:resource>
            <ns2:identifier>2045-2322</ns2:identifier>
        </ns2:identifiers>
    </ns1:general>
    <ns1:lifecycle>
        <ns1:upload_date>2016-08-23T11:53:04.000Z</ns1:upload_date>
        <ns1:status>44</ns1:status>
        <ns2:peer_reviewed>yes</ns2:peer_reviewed>
        <ns1:contribute seq="0">
            <ns1:role>46</ns1:role>
            <ns1:entity seq="0">
                <ns3:firstname>Jorg J. M.</ns3:firstname>
                <ns3:lastname>Massen</ns3:lastname>
            </ns1:entity>
            <ns1:entity seq="1">
                <ns3:institution>761</ns3:institution>
                <ns3:type>institution</ns3:type>
            </ns1:entity>
        </ns1:contribute>
        <ns1:contribute seq="1">
            <ns1:role>46</ns1:role>
            <ns1:entity seq="0">
                <ns3:firstname>Caroline</ns3:firstname>
                <ns3:lastname>Ritter</ns3:lastname>
            </ns1:entity>
            <ns1:entity seq="1">
                <ns3:institution>761</ns3:institution>
                <ns3:type>institution</ns3:type>
            </ns1:entity>
        </ns1:contribute>
        <ns1:contribute seq="2">
            <ns1:role>46</ns1:role>
            <ns1:entity seq="0">
                <ns3:firstname>Thomas</ns3:firstname>
                <ns3:lastname>Bugnyar</ns3:lastname>
            </ns1:entity>
            <ns1:entity seq="1">
                <ns3:institution>761</ns3:institution>
                <ns3:type>institution</ns3:type>
            </ns1:entity>
        </ns1:contribute>
        <ns1:contribute seq="3">
            <ns1:role>1557146</ns1:role>
            <ns1:entity seq="0">
                <ns3:firstname>Institutional</ns3:firstname>
                <ns3:lastname>Repository</ns3:lastname>
            </ns1:entity>
        </ns1:contribute>
        <ns1:contribute seq="4">
            <ns1:role>47</ns1:role>
            <ns1:entity seq="0">
                <ns3:institution>Nature Publishing Group</ns3:institution>
                <ns3:type>institution</ns3:type>
            </ns1:entity>
        </ns1:contribute>
        <ns2:infoeurepoversion>1556250</ns2:infoeurepoversion>
        <ns2:metadataqualitycheck>1557088</ns2:metadataqualitycheck>
    </ns1:lifecycle>
    <ns1:technical>
        <ns1:format>application/pdf</ns1:format>
        <ns1:size>650007</ns1:size>
    </ns1:technical>
    <ns1:rights>
        <ns1:cost>no</ns1:cost>
        <ns1:copyright>yes</ns1:copyright>
        <ns1:license>16</ns1:license>
        <ns2:infoeurepoaccess>1556227</ns2:infoeurepoaccess>
    </ns1:rights>
    <ns1:classification></ns1:classification>
    <ns1:organization>
        <ns8:hoschtyp>1552253</ns8:hoschtyp>
        <ns8:orgassignment>
            <ns8:faculty>A50</ns8:faculty>
            <ns8:department>A761</ns8:department>
        </ns8:orgassignment>
        <ns8:orgassignment>
            <ns8:faculty>A50</ns8:faculty>
            <ns8:department>A761</ns8:department>
        </ns8:orgassignment>
        <ns8:orgassignment>
            <ns8:faculty>A50</ns8:faculty>
            <ns8:department>A761</ns8:department>
        </ns8:orgassignment>
    </ns1:organization>
    <ns9:histkult>
        <ns9:reference_number>
            <ns9:reference>1557094</ns9:reference>
            <ns9:number>M1351-B17</ns9:number>
        </ns9:reference_number>
    </ns9:histkult>
    <ns12:digitalbook>
        <ns12:name_magazine language="en">Scientific Reports</ns12:name_magazine>
        <ns12:volume>5</ns12:volume>
        <ns12:from_page>15021</ns12:from_page>
        <ns12:releaseyear>2015</ns12:releaseyear>
    </ns12:digitalbook>
</ns0:uwmetadata>
```

## Mods

### Mods example 1

Mods metadata of a map.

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

### Mods example 2

Mods basic mode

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
              }
            ]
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
            "mandatory": 1
          },
          {
            "ui_value": "für Touristen",
            "xmlname": "subTitle",
            "input_type": "input_text",
            "label": "Subtitle"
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
                "mandatory": 1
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
              }
            ]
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
                  }
                ]
              }
            ]
          },
          {
            "ui_value": "G. Freytag & Berndt",
            "xmlname": "publisher",
            "input_type": "input_text",
            "label": "Publisher"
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
            "label": "Extent"
          },
          {
            "ui_value": "mehrfarb.",
            "xmlname": "form",
            "input_type": "input_text",
            "label": "Form"
          },
          {
            "ui_value": "58 x 55 cm",
            "xmlname": "extent",
            "input_type": "input_text",
            "label": "Extent"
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
            "label": "Record content source"
          },
          {
            "ui_value": "Maschinell erzeugt",
            "xmlname": "recordOrigin",
            "input_type": "input_text",
            "label": "Record origin"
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
                  }
                ]
              }
            ]
          },
          {
            "ui_value": "rakwb",
            "xmlname": "descriptionStandard",
            "input_type": "select",
            "label": "Description standard"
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
          }
        ]
      }
    ],
    "status": 200
  }
}
```
### Mods example 3

Mods XML format

```xml
<mods:mods xmlns:mods="http://www.loc.gov/mods/v3">
  <mods:identifier type="ac-number">AC04090285</mods:identifier>
  <mods:language>
    <mods:languageTerm authority="iso639-2b" type="code">ger</mods:languageTerm>
  </mods:language>
  <mods:name authority="gnd" authorityURI="http://d-nb.info/gnd/" type="personal" valueURI="http://d-nb.info/gnd/121309096">
    <mods:namePart type="given">Gustav</mods:namePart>
    <mods:namePart type="family">Freytag</mods:namePart>
    <mods:role>
      <mods:roleTerm authority="marcrelator" type="code">edt</mods:roleTerm>
    </mods:role>
  </mods:name>
  <mods:titleInfo>
    <mods:title>Karte der Dachstein-Gruppe</mods:title>
    <mods:subTitle>für Touristen</mods:subTitle>
  </mods:titleInfo>
  <mods:relatedItem type="series">
    <mods:titleInfo>
      <mods:title>Touristenkarten</mods:title>
    </mods:titleInfo>
  </mods:relatedItem>
  <mods:classification authority="bkl" authorityURI="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/classification/" valueURI="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0/classification/cls_10/1065197">Deutschland, Österreich, Schweiz &lt;Geographie&gt;</mods:classification>
  <mods:subject>
    <mods:geographic authority="gnd" authorityURI="http://d-nb.info/gnd/" valueURI="http://d-nb.info/gnd/4010858-2">Dachstein</mods:geographic>
    <mods:topic authority="gnd">Karte</mods:topic>
  </mods:subject>
  <mods:originInfo>
    <mods:dateIssued encoding="w3cdtf" keyDate="yes">1931</mods:dateIssued>
    <mods:place>
      <mods:placeTerm type="text">Wien</mods:placeTerm>
    </mods:place>
    <mods:publisher>G. Freytag &amp; Berndt</mods:publisher>
  </mods:originInfo>
  <mods:physicalDescription>
    <mods:extent>1 Kt.</mods:extent>
    <mods:form>mehrfarb.</mods:form>
    <mods:extent>58 x 55 cm</mods:extent>
  </mods:physicalDescription>
  <mods:recordInfo>
    <mods:recordContentSource>Universitätsbibliothek Wien</mods:recordContentSource>
    <mods:recordOrigin>Maschinell erzeugt</mods:recordOrigin>
    <mods:languageOfCataloging>
      <mods:languageTerm authority="iso639-2b" type="code">ger</mods:languageTerm>
    </mods:languageOfCataloging>
    <mods:descriptionStandard>rakwb</mods:descriptionStandard>
  </mods:recordInfo>
  <mods:note type="statement of responsibility">Bestand der Kartensammlung der Fachbereichsbibliothek Geographie und Regionalforschung, Universität Wien</mods:note>
  <mods:accessCondition type="use and reproduction">http://creativecommons.org/publicdomain/mark/1.0/</mods:accessCondition>
</mods:mods>
```