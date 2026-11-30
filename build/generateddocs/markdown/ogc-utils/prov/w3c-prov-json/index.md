
# W3C PROV-JSON (Schema)

`ogc.ogc-utils.prov.w3c-prov-json` *v0.1*

The PROV-JSON serialization: a non-normative, flat, statement-oriented JSON encoding of the W3C PROV data model (W3C Member Submission). A profile of the W3C PROV Representation Base.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

# W3C PROV-JSON

PROV-JSON is a non-normative W3C Member Submission (not a Recommendation) predating PROV-JSONLD.
It has no *official* published JSON Schema — the format is described only in prose in the
submission — so this block references the specification directly (`sources`) and additionally
supplies its own JSON Schema, written to capture that prose as an enforceable structural
constraint (see below), rather than treating a third-party schema as normative. It is the flat,
statement-keyed sibling of [`ogc.ogc-utils.prov.w3c-prov-jsonld`](bblocks://ogc.ogc-utils.prov.w3c-prov-jsonld)
(W3C PROV-JSONLD): both group records by relation type, but PROV-JSON has no context/graph blocks
and is not linked data.

## W3C PROV-JSON vs. OGC PROV JSON ([`ogc.ogc-utils.prov`](bblocks://ogc.ogc-utils.prov)) - not the same shape

Both are JSON encodings of the same underlying PROV-DM concepts, but they structure records
completely differently - **this is not a case of one being "the JSON form" of the other**:

| | W3C PROV-JSON (this block) | OGC PROV Chain ([`ogc.ogc-utils.prov`](bblocks://ogc.ogc-utils.prov)) |
|---|---|---|
| Top-level grouping | By **record/relation type** (`entity`, `activity`, `wasGeneratedBy`, ...) | By **individual record**, each self-describing via its own `provType` field |
| Shape | Object of objects: `{"entity": {"id1": {...}, "id2": {...}}, ...}` | Either a flat **array** of `{id, provType, ...}` records, or a single **nested object** embedding related records inline |
| Cross-references between records | Always a bare identifier (string, or array of strings) | Array form: bare identifier (like PROV-JSON). Object form: the related record is **embedded inline**, not referenced |
| Nesting one record inside another | **Never** (only `bundle` nests, and that's a distinct PROV concept - a sub-graph, not a record) | **Yes**, in its object form - that's the whole point of that form |

This block's [JSON Schema](https://ogcincubator.github.io/bblocks-docs/create/schema) enforces the
"never nests a record inside another" rule structurally: every attribute value must be a literal,
a PROV-JSON typed-value wrapper (`{"$": ..., "type": ...}`), or an array of these - never an object
embedding a full nested record. Feeding this block's schema a document using OGC PROV Chain's
nested-object style (e.g. `"wasGeneratedBy": {"id": "...", "provType": "Activity", ...}` instead of
`"wasGeneratedBy": {"_:id1": {"prov:activity": "..."}}`) fails validation - that's precisely the
distinction this schema exists to catch.

This block's [Transforms](https://ogcincubator.github.io/bblocks-docs/create/transforms) to and
from W3C PROV-JSONLD and the other W3C PROV representations always produce/consume this
never-nested shape, since they go through the `prov` library's own native PROV-JSON
parser/serializer rather than any hand-written conversion logic.


## Examples

### A minimal CWL-style run (activity, plan-qualified and plain association, generation)
#### json
```json
{
  "prefix": {
    "ex": "https://example.org/cwlprov/"
  },
  "entity": {
    "ex:plan/main": {},
    "ex:data/output.txt": {}
  },
  "activity": {
    "ex:activity/step1": {
      "prov:startTime": "2024-01-01T00:00:00+00:00",
      "prov:endTime": "2024-01-01T00:01:00+00:00"
    }
  },
  "agent": {
    "ex:engine/cwltool": {
      "prov:type": {
        "$": "prov:SoftwareAgent",
        "type": "xsd:QName"
      }
    }
  },
  "wasAssociatedWith": {
    "_:id1": {
      "prov:activity": "ex:activity/step1",
      "prov:agent": "ex:engine/cwltool",
      "prov:plan": "ex:plan/main"
    },
    "_:id2": {
      "prov:activity": "ex:activity/step1",
      "prov:agent": "ex:engine/cwltool"
    }
  },
  "wasGeneratedBy": {
    "_:id3": {
      "prov:entity": "ex:data/output.txt",
      "prov:activity": "ex:activity/step1"
    }
  }
}

```


### A real-world cwltool provenance run, as used directly in the OGC API - Processes Provenance Extension (https://docs.ogc.org/DRAFTS/26-038.html) - this is the extension's own job_prov.json fixture, unmodified, and is the source document the other profiles' "ogcapi-processes-job" examples were re-serialized from
#### json
```json
{
  "prefix": {
    "wfprov": "http://purl.org/wf4ever/wfprov#",
    "wfdesc": "http://purl.org/wf4ever/wfdesc#",
    "cwlprov": "https://w3id.org/cwl/prov#",
    "foaf": "http://xmlns.com/foaf/0.1/",
    "schema": "http://schema.org/",
    "orcid": "https://orcid.org/",
    "id": "urn:uuid:",
    "data": "urn:hash::sha1:",
    "sha256": "nih:sha-256;",
    "researchobject": "arcp://uuid,53f5a04e-b531-466d-81be-62c34a1431ba/",
    "metadata": "arcp://uuid,53f5a04e-b531-466d-81be-62c34a1431ba/metadata/",
    "provenance": "arcp://uuid,53f5a04e-b531-466d-81be-62c34a1431ba/metadata/provenance/",
    "wf": "arcp://uuid,53f5a04e-b531-466d-81be-62c34a1431ba/workflow/packed.cwl#",
    "input": "arcp://uuid,53f5a04e-b531-466d-81be-62c34a1431ba/workflow/primary-job.json#",
    "doi": "https://doi.org/",
    "wf4ever": "http://purl.org/wf4ever/wf4ever#",
    "loc0": "https://hirondelle.crim.ca/",
    "loc1": "https://github.com/crim-ca/",
    "loc2": "http://pavics-weaver.readthedocs.org/en/",
    "loc3": "https://hirondelle.crim.ca/weaver/processes/EchoProcess/jobs/",
    "loc4": "https://hirondelle.crim.ca/weaver/processes/"
  },
  "agent": {
    "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c": [
      {},
      {
        "prov:type": {
          "$": "foaf:OnlineAccount",
          "type": "xsd:QName"
        },
        "prov:location": {
          "$": "loc0:weaver",
          "type": "xsd:QName"
        },
        "cwlprov:hostname": "hirondelle.crim.ca"
      },
      {
        "prov:type": {
          "$": "foaf:OnlineAccount",
          "type": "xsd:QName"
        },
        "prov:label": "weaver-worker@crim-ca/weaver:6.9.0-dev2",
        "foaf:accountName": "weaver-worker@crim-ca/weaver:6.9.0-dev2"
      }
    ],
    "id:_6e5f8b71-eb5c-45d8-a497-7f6df55e1990": {
      "prov:type": [
        {
          "$": "prov:SoftwareAgent",
          "type": "xsd:QName"
        },
        {
          "$": "schema:SoftwareApplication",
          "type": "xsd:QName"
        }
      ],
      "prov:label": "weaver-worker@crim-ca/weaver:6.9.0-dev2",
      "foaf:name": "weaver-worker@crim-ca/weaver:6.9.0-dev2",
      "foaf:account": {
        "$": "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c",
        "type": "xsd:QName"
      },
      "schema:name": "weaver-worker@crim-ca/weaver:6.9.0-dev2"
    },
    "id:d57aaff6-a93f-4927-a2d8-112beb358d4d": {
      "prov:type": [
        {
          "$": "prov:SoftwareAgent",
          "type": "xsd:QName"
        },
        {
          "$": "wfprov:WorkflowEngine",
          "type": "xsd:QName"
        }
      ],
      "prov:label": "cwltool 3.1.20260108082145"
    },
    "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067": {
      "prov:generalEntity": "data:_644e201526525f62152815a76a2dc773450f3dd9",
      "prov:specificEntity": "doi:_10.5281_zenodo.14210717",
      "prov:type": {
        "$": "prov:SoftwareAgent",
        "type": "xsd:QName"
      },
      "prov:location": {
        "$": "loc0:weaver",
        "type": "xsd:QName"
      },
      "prov:label": [
        "crim-ca/weaver:6.9.0-dev2",
        "Weaver is an Execution Management Service (EMS) that allows the execution of workflows chaining various applications and Web Processing Services (WPS) inputs and outputs. Remote execution is deferred by the EMS to an Application Deployment and Execution Service (ADES), as defined by Common Workflow Language (CWL) configurations."
      ]
    }
  },
  "actedOnBehalfOf": {
    "_:id1": {
      "prov:delegate": "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c",
      "prov:responsible": "id:_6e5f8b71-eb5c-45d8-a497-7f6df55e1990"
    },
    "_:id2": {
      "prov:delegate": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067",
      "prov:responsible": "id:_6e5f8b71-eb5c-45d8-a497-7f6df55e1990"
    }
  },
  "wasStartedBy": {
    "_:id3": {
      "prov:activity": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:starter": "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c",
      "prov:time": "2026-01-15T16:46:10.775855"
    },
    "_:id4": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:starter": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:time": "2026-01-15T16:46:10.775984"
    },
    "_:id5": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:trigger": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067"
    },
    "_:id6": {
      "prov:activity": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:trigger": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:45:56.964000+00:00"
    }
  },
  "activity": {
    "id:_53f5a04e-b531-466d-81be-62c34a1431ba": {
      "prov:startTime": "2026-01-15T16:46:10.775907",
      "prov:type": {
        "$": "wfprov:WorkflowRun",
        "type": "xsd:QName"
      },
      "prov:label": "Run of workflow/packed.cwl#main"
    }
  },
  "wasAssociatedWith": {
    "_:id7": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:agent": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:plan": "wf:main"
    }
  },
  "entity": {
    "data:_644e201526525f62152815a76a2dc773450f3dd9": {
      "prov:type": {
        "$": "prov:PrimarySource",
        "type": "xsd:QName"
      },
      "prov:label": "Source code repository",
      "prov:location": {
        "$": "loc1:weaver",
        "type": "xsd:QName"
      }
    },
    "data:_3102f6d7a018ebae572f457d711ed7e1e7a11bc2": {
      "prov:type": {
        "$": "prov:Organization",
        "type": "xsd:QName"
      },
      "foaf:name": "Computer Research Institute of Montr\u00e9al",
      "schema:name": "Computer Research Institute of Montr\u00e9al"
    },
    "data:_838cdfa4bbf09d1aedd26d79b46bfa8778ede2e0": {
      "foaf:name": "crim-ca/weaver",
      "schema:name": "crim-ca/weaver",
      "prov:location": {
        "$": "loc2:latest",
        "type": "xsd:QName"
      },
      "prov:type": {
        "$": "prov:Organization",
        "type": "xsd:QName"
      },
      "prov:label": "Server Provider"
    },
    "id:_53f5a04e-b531-466d-81be-62c34a1431ba": {
      "prov:type": {
        "$": "wfdesc:ProcessRun",
        "type": "xsd:QName"
      },
      "prov:location": {
        "$": "loc3:53f5a04e-b531-466d-81be-62c34a1431ba",
        "type": "xsd:QName"
      },
      "prov:label": "Job Information"
    },
    "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067_EchoProcess": {
      "prov:type": {
        "$": "wfdesc:Process",
        "type": "xsd:QName"
      },
      "prov:location": {
        "$": "loc4:EchoProcess",
        "type": "xsd:QName"
      },
      "prov:label": "Process Description"
    },
    "wf:main": {
      "prov:type": [
        {
          "$": "wfdesc:Process",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Plan",
          "type": "xsd:QName"
        }
      ],
      "prov:label": "Prospective provenance"
    },
    "data:_0cf60d40470fde378076afacf5812f961208a018": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "Value2"
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "Value2"
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "Value2"
      }
    ],
    "id:cb4c5d07-5b7e-435f-882c-afe14e061f4b": {
      "prov:value": {
        "$": "10.3",
        "type": "xsd:double"
      }
    },
    "data:_9ddf13e345a6b6376bc2fa817bd4b749f4cfae72": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "2021-03-06T07:21:00"
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "2021-03-06T07:21:00"
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        "prov:value": "2021-03-06T07:21:00"
      }
    ],
    "id:f01a7e80-f451-4047-93c0-587666a9847a": {
      "prov:value": {
        "$": "3.14159",
        "type": "xsd:double"
      }
    },
    "id:a19d9289-ab50-4d85-a241-4ef9a0e36deb": {
      "prov:value": {
        "$": "1",
        "type": "xsd:int"
      }
    },
    "id:_5e4614e1-101d-4be2-8b66-24f770b3435f": {
      "prov:value": {
        "$": "2",
        "type": "xsd:int"
      }
    },
    "id:a45ad975-3387-4b7c-ac1c-a268c65927d1": {
      "prov:value": {
        "$": "3",
        "type": "xsd:int"
      }
    },
    "id:_056f6ec9-f5ca-4630-8b6e-171ea0fe8f3f": {
      "prov:value": {
        "$": "4",
        "type": "xsd:int"
      }
    },
    "id:b4c63361-5926-4b48-be43-df94727a79da": {
      "prov:value": {
        "$": "5",
        "type": "xsd:int"
      }
    },
    "id:a68017f5-e2f6-441c-b4ad-cf94dec801d7": {
      "prov:value": {
        "$": "6",
        "type": "xsd:int"
      }
    },
    "id:c68b1b94-7f88-4cda-87da-f5e68beabe42": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "data:_1ed7ac15d56fc9b6257234caebf4bed6e559b53c": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:_5f78096f-fce2-49b1-aa6d-941927d15dcc": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "data:fb3b7d0ef0d175962d9a89b97cc16921cf2983eb": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:f0020803-854b-4bd3-a70a-f6317d3a6524": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "data:_82f6bd8f98adc472eb9e350df9d64c102da0bcb5": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:_6e88c002-b8f6-488e-977f-21ad51073fc6": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "id:_8edd155f-17b1-48d6-ae93-bad0390c9ef3": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "data:fc6f6f7466a49edf8dd6d0aa6d30457c85263b2d": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:d4ac4ab8-25a3-4412-82b6-07b92da98795": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "data:ec3fe43f2db3829507e574b5b9b1b84547d48f19": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:c790f3f7-ac11-4d13-9c71-4d68c73ed040": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "data:_795e8291ebb709a1bc71824449570f94f082a02b": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:_6815d3c5-fa14-4153-befe-a5fddc285b06": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "id:_88e9a099-e5d4-45f9-8402-c8082168a6f0": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "data:_3f88b16b3b80316d30a93bc4035da306170884e2": [
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      },
      {
        "prov:type": {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        }
      }
    ],
    "id:_54f9b9d5-641c-4e66-8c9d-c65f2ad0be63": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ]
    },
    "id:fc017dcf-09ec-4cbf-81ac-741b5a61b482": {
      "prov:value": {
        "$": "10.3",
        "type": "xsd:double"
      }
    },
    "id:_0df32fa2-e262-458f-b1df-5e749c1b19f4": {
      "prov:value": {
        "$": "3.14159",
        "type": "xsd:double"
      }
    },
    "id:_5226c081-e3dc-4963-987b-92142bd75102": {
      "prov:value": {
        "$": "1",
        "type": "xsd:int"
      }
    },
    "id:f30572d8-60e4-4221-80a7-cb76e1007e9a": {
      "prov:value": {
        "$": "2",
        "type": "xsd:int"
      }
    },
    "id:a1aa3cbf-8435-4f94-aeb6-110922551843": {
      "prov:value": {
        "$": "3",
        "type": "xsd:int"
      }
    },
    "id:_2a95bd87-116b-42f4-8525-428de8743778": {
      "prov:value": {
        "$": "4",
        "type": "xsd:int"
      }
    },
    "id:bde07acc-95a9-46f6-be09-6467fa7bd8b8": {
      "prov:value": {
        "$": "5",
        "type": "xsd:int"
      }
    },
    "id:_6d234b31-69fb-4949-b096-924f234097a1": {
      "prov:value": {
        "$": "6",
        "type": "xsd:int"
      }
    },
    "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "id:_109d6043-7fad-428f-a563-a99a4ebd6dda": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "input",
      "cwlprov:nameroot": "input",
      "cwlprov:nameext": ""
    },
    "id:_5ec5c130-692c-48d5-9cef-be41cec00d11": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "input_9i61gfqe",
      "cwlprov:nameroot": "input_9i61gfqe",
      "cwlprov:nameext": ""
    },
    "id:_9c60ce13-37d4-4dd2-98f5-d1c3bea1f304": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "input_50x5752r",
      "cwlprov:nameroot": "input_50x5752r",
      "cwlprov:nameext": ""
    },
    "id:_1b6185c0-b83d-431b-a2ba-7c2b026b1823": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "id:_160a1cd9-6384-4828-b627-a02e478365fb": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "input__cdpaqkt",
      "cwlprov:nameroot": "input__cdpaqkt",
      "cwlprov:nameext": ""
    },
    "id:ef9384d4-880f-4398-9e10-1bce1d54e51e": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "ew-hh.tiff",
      "cwlprov:nameroot": "ew-hh",
      "cwlprov:nameext": ".tiff"
    },
    "id:_043749d9-938e-4aa4-b5ae-12fc699dbcc9": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "input_9mob2l0c",
      "cwlprov:nameroot": "input_9mob2l0c",
      "cwlprov:nameext": ""
    },
    "id:c14eb1fb-b860-4cfb-ba2c-c9f2f4f5d4e5": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "id:fbb085ae-d3ad-4639-a448-b01188f1ce9f": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "GetFeature.json",
      "cwlprov:nameroot": "GetFeature",
      "cwlprov:nameext": ".json"
    },
    "id:_5a1aa540-dfb8-46d5-8391-0b59b865747f": {
      "prov:value": {
        "$": "10.3",
        "type": "xsd:double"
      }
    },
    "id:_0aebe062-805e-4853-9d80-dbc5107a8bdb": {
      "prov:value": {
        "$": "3.14159",
        "type": "xsd:double"
      }
    },
    "id:_6a99e0ba-c671-4471-aa33-4cc523e0f428": {
      "prov:value": {
        "$": "1",
        "type": "xsd:int"
      }
    },
    "id:_64c45605-d8a9-4a56-929d-47dcad5543f1": {
      "prov:value": {
        "$": "2",
        "type": "xsd:int"
      }
    },
    "id:b557ccae-b5e3-43ce-bc06-f39d3e12f67f": {
      "prov:value": {
        "$": "3",
        "type": "xsd:int"
      }
    },
    "id:f55d0d44-4cb4-4cd2-a336-7bac9e265583": {
      "prov:value": {
        "$": "4",
        "type": "xsd:int"
      }
    },
    "id:c8dbab29-6641-40d9-b5c1-626872f5337d": {
      "prov:value": {
        "$": "5",
        "type": "xsd:int"
      }
    },
    "id:_9718f0ee-b250-4d33-a6df-4b8ad72bf150": {
      "prov:value": {
        "$": "6",
        "type": "xsd:int"
      }
    },
    "id:_79e5fa0b-4998-46da-bbe8-920533c7940b": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "id:a326f7d5-60b5-4b9d-802f-58f2411c993e": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "id:_96f693e2-3eac-4a04-8887-7285b7605f49": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "prov:Collection",
          "type": "xsd:QName"
        }
      ]
    },
    "data:da39a3ee5e6b4b0d3255bfef95601890afd80709": {
      "prov:type": {
        "$": "wfprov:Artifact",
        "type": "xsd:QName"
      }
    },
    "id:a9b3da73-190e-4a3a-affb-a12396f0eac3": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "stderr.log",
      "cwlprov:nameroot": "stderr",
      "cwlprov:nameext": ".log"
    },
    "data:adc83b19e793491b1c6ea0fd8b46cd9f32e592fc": {
      "prov:type": {
        "$": "wfprov:Artifact",
        "type": "xsd:QName"
      }
    },
    "id:e66cf62a-753e-459e-b2f4-06f99396ca08": {
      "prov:type": [
        {
          "$": "wfprov:Artifact",
          "type": "xsd:QName"
        },
        {
          "$": "wf4ever:File",
          "type": "xsd:QName"
        }
      ],
      "cwlprov:basename": "stdout.log",
      "cwlprov:nameroot": "stdout",
      "cwlprov:nameext": ".log"
    }
  },
  "wasDerivedFrom": {
    "_:id8": {
      "prov:generatedEntity": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067",
      "prov:usedEntity": "data:_644e201526525f62152815a76a2dc773450f3dd9",
      "prov:type": {
        "$": "prov:PrimarySource",
        "type": "xsd:QName"
      }
    },
    "_:id9": {
      "prov:generatedEntity": "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c",
      "prov:usedEntity": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067"
    },
    "_:id10": {
      "prov:generatedEntity": "data:_838cdfa4bbf09d1aedd26d79b46bfa8778ede2e0",
      "prov:usedEntity": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067"
    }
  },
  "specializationOf": {
    "_:id11": {
      "prov:specificEntity": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067",
      "prov:generalEntity": "id:dc49c9ee-a913-4e5c-b89a-2201af36af9c"
    },
    "_:id12": {
      "prov:specificEntity": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:generalEntity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba"
    },
    "_:id13": {
      "prov:specificEntity": "id:_5f78096f-fce2-49b1-aa6d-941927d15dcc",
      "prov:generalEntity": "data:_1ed7ac15d56fc9b6257234caebf4bed6e559b53c"
    },
    "_:id14": {
      "prov:specificEntity": "id:f0020803-854b-4bd3-a70a-f6317d3a6524",
      "prov:generalEntity": "data:fb3b7d0ef0d175962d9a89b97cc16921cf2983eb"
    },
    "_:id15": {
      "prov:specificEntity": "id:_6e88c002-b8f6-488e-977f-21ad51073fc6",
      "prov:generalEntity": "data:_82f6bd8f98adc472eb9e350df9d64c102da0bcb5"
    },
    "_:id16": {
      "prov:specificEntity": "id:d4ac4ab8-25a3-4412-82b6-07b92da98795",
      "prov:generalEntity": "data:fc6f6f7466a49edf8dd6d0aa6d30457c85263b2d"
    },
    "_:id17": {
      "prov:specificEntity": "id:c790f3f7-ac11-4d13-9c71-4d68c73ed040",
      "prov:generalEntity": "data:ec3fe43f2db3829507e574b5b9b1b84547d48f19"
    },
    "_:id18": {
      "prov:specificEntity": "id:_6815d3c5-fa14-4153-befe-a5fddc285b06",
      "prov:generalEntity": "data:_795e8291ebb709a1bc71824449570f94f082a02b"
    },
    "_:id19": {
      "prov:specificEntity": "id:_54f9b9d5-641c-4e66-8c9d-c65f2ad0be63",
      "prov:generalEntity": "data:_3f88b16b3b80316d30a93bc4035da306170884e2"
    },
    "_:id20": {
      "prov:specificEntity": "id:_109d6043-7fad-428f-a563-a99a4ebd6dda",
      "prov:generalEntity": "data:_1ed7ac15d56fc9b6257234caebf4bed6e559b53c"
    },
    "_:id21": {
      "prov:specificEntity": "id:_5ec5c130-692c-48d5-9cef-be41cec00d11",
      "prov:generalEntity": "data:fb3b7d0ef0d175962d9a89b97cc16921cf2983eb"
    },
    "_:id22": {
      "prov:specificEntity": "id:_9c60ce13-37d4-4dd2-98f5-d1c3bea1f304",
      "prov:generalEntity": "data:_82f6bd8f98adc472eb9e350df9d64c102da0bcb5"
    },
    "_:id23": {
      "prov:specificEntity": "id:_160a1cd9-6384-4828-b627-a02e478365fb",
      "prov:generalEntity": "data:fc6f6f7466a49edf8dd6d0aa6d30457c85263b2d"
    },
    "_:id24": {
      "prov:specificEntity": "id:ef9384d4-880f-4398-9e10-1bce1d54e51e",
      "prov:generalEntity": "data:ec3fe43f2db3829507e574b5b9b1b84547d48f19"
    },
    "_:id25": {
      "prov:specificEntity": "id:_043749d9-938e-4aa4-b5ae-12fc699dbcc9",
      "prov:generalEntity": "data:_795e8291ebb709a1bc71824449570f94f082a02b"
    },
    "_:id26": {
      "prov:specificEntity": "id:fbb085ae-d3ad-4639-a448-b01188f1ce9f",
      "prov:generalEntity": "data:_3f88b16b3b80316d30a93bc4035da306170884e2"
    },
    "_:id27": {
      "prov:specificEntity": "id:a9b3da73-190e-4a3a-affb-a12396f0eac3",
      "prov:generalEntity": "data:da39a3ee5e6b4b0d3255bfef95601890afd80709"
    },
    "_:id28": {
      "prov:specificEntity": "id:e66cf62a-753e-459e-b2f4-06f99396ca08",
      "prov:generalEntity": "data:adc83b19e793491b1c6ea0fd8b46cd9f32e592fc"
    }
  },
  "wasAttributedTo": {
    "_:id29": {
      "prov:entity": "data:_3102f6d7a018ebae572f457d711ed7e1e7a11bc2",
      "prov:agent": "data:_644e201526525f62152815a76a2dc773450f3dd9"
    },
    "_:id30": {
      "prov:entity": "data:_838cdfa4bbf09d1aedd26d79b46bfa8778ede2e0",
      "prov:agent": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067"
    }
  },
  "alternateOf": {
    "_:id31": {
      "prov:alternate1": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:alternate2": "id:_53f5a04e-b531-466d-81be-62c34a1431ba"
    }
  },
  "wasGeneratedBy": {
    "_:id32": {
      "prov:entity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:activity": "data:_4e5feeeb8209de47c8dfb7c3f50a893e505af067_EchoProcess"
    },
    "_:id33": {
      "prov:entity": "data:_0cf60d40470fde378076afacf5812f961208a018",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_stringOutput",
        "type": "xsd:QName"
      }
    },
    "_:id34": {
      "prov:entity": "id:_5a1aa540-dfb8-46d5-8391-0b59b865747f",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_measureOutput",
        "type": "xsd:QName"
      }
    },
    "_:id35": {
      "prov:entity": "data:_9ddf13e345a6b6376bc2fa817bd4b749f4cfae72",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_dateOutput",
        "type": "xsd:QName"
      }
    },
    "_:id36": {
      "prov:entity": "id:_0aebe062-805e-4853-9d80-dbc5107a8bdb",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_doubleOutput",
        "type": "xsd:QName"
      }
    },
    "_:id37": {
      "prov:entity": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_arrayOutput",
        "type": "xsd:QName"
      }
    },
    "_:id38": {
      "prov:entity": "id:_109d6043-7fad-428f-a563-a99a4ebd6dda",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_complexObjectOutput",
        "type": "xsd:QName"
      }
    },
    "_:id39": {
      "prov:entity": "id:a326f7d5-60b5-4b9d-802f-58f2411c993e",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_geometryOutput",
        "type": "xsd:QName"
      }
    },
    "_:id40": {
      "prov:entity": "id:_160a1cd9-6384-4828-b627-a02e478365fb",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_boundingBoxOutput",
        "type": "xsd:QName"
      }
    },
    "_:id41": {
      "prov:entity": "id:_96f693e2-3eac-4a04-8887-7285b7605f49",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_imagesOutput",
        "type": "xsd:QName"
      }
    },
    "_:id42": {
      "prov:entity": "id:fbb085ae-d3ad-4639-a448-b01188f1ce9f",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_featureCollectionOutput",
        "type": "xsd:QName"
      }
    },
    "_:id43": {
      "prov:entity": "id:a9b3da73-190e-4a3a-affb-a12396f0eac3",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_PACKAGE_OUTPUT_HOOK_LOG_a5f8bd13-1ab3-4633-9219-810292b59056",
        "type": "xsd:QName"
      }
    },
    "_:id44": {
      "prov:entity": "id:e66cf62a-753e-459e-b2f4-06f99396ca08",
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:time": "2026-01-15T16:46:11.414795",
      "prov:role": {
        "$": "wf:main_primary_PACKAGE_OUTPUT_HOOK_LOG_b62df1f5-a3e7-412c-bdc0-0451aa8a4d93",
        "type": "xsd:QName"
      }
    }
  },
  "used": {
    "_:id45": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "data:_0cf60d40470fde378076afacf5812f961208a018",
      "prov:time": "2026-01-15T16:46:10.807817",
      "prov:role": {
        "$": "wf:main_stringInput",
        "type": "xsd:QName"
      }
    },
    "_:id46": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:cb4c5d07-5b7e-435f-882c-afe14e061f4b",
      "prov:time": "2026-01-15T16:46:10.807975",
      "prov:role": {
        "$": "wf:main_measureInput",
        "type": "xsd:QName"
      }
    },
    "_:id47": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "data:_9ddf13e345a6b6376bc2fa817bd4b749f4cfae72",
      "prov:time": "2026-01-15T16:46:10.808789",
      "prov:role": {
        "$": "wf:main_dateInput",
        "type": "xsd:QName"
      }
    },
    "_:id48": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:f01a7e80-f451-4047-93c0-587666a9847a",
      "prov:time": "2026-01-15T16:46:10.808944",
      "prov:role": {
        "$": "wf:main_doubleInput",
        "type": "xsd:QName"
      }
    },
    "_:id49": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:time": "2026-01-15T16:46:10.809545",
      "prov:role": {
        "$": "wf:main_arrayInput",
        "type": "xsd:QName"
      }
    },
    "_:id50": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_5f78096f-fce2-49b1-aa6d-941927d15dcc",
      "prov:time": "2026-01-15T16:46:10.810650",
      "prov:role": {
        "$": "wf:main_complexObjectInput",
        "type": "xsd:QName"
      }
    },
    "_:id51": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_8edd155f-17b1-48d6-ae93-bad0390c9ef3",
      "prov:time": "2026-01-15T16:46:10.812817",
      "prov:role": {
        "$": "wf:main_geometryInput",
        "type": "xsd:QName"
      }
    },
    "_:id52": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:d4ac4ab8-25a3-4412-82b6-07b92da98795",
      "prov:time": "2026-01-15T16:46:10.813646",
      "prov:role": {
        "$": "wf:main_boundingBoxInput",
        "type": "xsd:QName"
      }
    },
    "_:id53": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_88e9a099-e5d4-45f9-8402-c8082168a6f0",
      "prov:time": "2026-01-15T16:46:11.100961",
      "prov:role": {
        "$": "wf:main_imagesInput",
        "type": "xsd:QName"
      }
    },
    "_:id54": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_54f9b9d5-641c-4e66-8c9d-c65f2ad0be63",
      "prov:time": "2026-01-15T16:46:11.101847",
      "prov:role": {
        "$": "wf:main_featureCollectionInput",
        "type": "xsd:QName"
      }
    },
    "_:id55": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "data:_0cf60d40470fde378076afacf5812f961208a018",
      "prov:time": "2026-01-15T16:46:11.105949",
      "prov:role": {
        "$": "wf:main_EchoProcess_stringInput",
        "type": "xsd:QName"
      }
    },
    "_:id56": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:fc017dcf-09ec-4cbf-81ac-741b5a61b482",
      "prov:time": "2026-01-15T16:46:11.106052",
      "prov:role": {
        "$": "wf:main_EchoProcess_measureInput",
        "type": "xsd:QName"
      }
    },
    "_:id57": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "data:_9ddf13e345a6b6376bc2fa817bd4b749f4cfae72",
      "prov:time": "2026-01-15T16:46:11.106625",
      "prov:role": {
        "$": "wf:main_EchoProcess_dateInput",
        "type": "xsd:QName"
      }
    },
    "_:id58": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_0df32fa2-e262-458f-b1df-5e749c1b19f4",
      "prov:time": "2026-01-15T16:46:11.106731",
      "prov:role": {
        "$": "wf:main_EchoProcess_doubleInput",
        "type": "xsd:QName"
      }
    },
    "_:id59": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:time": "2026-01-15T16:46:11.107097",
      "prov:role": {
        "$": "wf:main_EchoProcess_arrayInput",
        "type": "xsd:QName"
      }
    },
    "_:id60": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_109d6043-7fad-428f-a563-a99a4ebd6dda",
      "prov:time": "2026-01-15T16:46:11.107662",
      "prov:role": {
        "$": "wf:main_EchoProcess_complexObjectInput",
        "type": "xsd:QName"
      }
    },
    "_:id61": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_1b6185c0-b83d-431b-a2ba-7c2b026b1823",
      "prov:time": "2026-01-15T16:46:11.108679",
      "prov:role": {
        "$": "wf:main_EchoProcess_geometryInput",
        "type": "xsd:QName"
      }
    },
    "_:id62": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:_160a1cd9-6384-4828-b627-a02e478365fb",
      "prov:time": "2026-01-15T16:46:11.109174",
      "prov:role": {
        "$": "wf:main_EchoProcess_boundingBoxInput",
        "type": "xsd:QName"
      }
    },
    "_:id63": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:c14eb1fb-b860-4cfb-ba2c-c9f2f4f5d4e5",
      "prov:time": "2026-01-15T16:46:11.401124",
      "prov:role": {
        "$": "wf:main_EchoProcess_imagesInput",
        "type": "xsd:QName"
      }
    },
    "_:id64": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:entity": "id:fbb085ae-d3ad-4639-a448-b01188f1ce9f",
      "prov:time": "2026-01-15T16:46:11.401851",
      "prov:role": {
        "$": "wf:main_EchoProcess_featureCollectionInput",
        "type": "xsd:QName"
      }
    }
  },
  "hadMember": {
    "_:id65": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:a19d9289-ab50-4d85-a241-4ef9a0e36deb"
    },
    "_:id66": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:_5e4614e1-101d-4be2-8b66-24f770b3435f"
    },
    "_:id67": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:a45ad975-3387-4b7c-ac1c-a268c65927d1"
    },
    "_:id68": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:_056f6ec9-f5ca-4630-8b6e-171ea0fe8f3f"
    },
    "_:id69": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:b4c63361-5926-4b48-be43-df94727a79da"
    },
    "_:id70": {
      "prov:collection": "id:c68b1b94-7f88-4cda-87da-f5e68beabe42",
      "prov:entity": "id:a68017f5-e2f6-441c-b4ad-cf94dec801d7"
    },
    "_:id71": {
      "prov:collection": "id:_8edd155f-17b1-48d6-ae93-bad0390c9ef3",
      "prov:entity": "id:f0020803-854b-4bd3-a70a-f6317d3a6524"
    },
    "_:id72": {
      "prov:collection": "id:_8edd155f-17b1-48d6-ae93-bad0390c9ef3",
      "prov:entity": "id:_6e88c002-b8f6-488e-977f-21ad51073fc6"
    },
    "_:id73": {
      "prov:collection": "id:_88e9a099-e5d4-45f9-8402-c8082168a6f0",
      "prov:entity": "id:c790f3f7-ac11-4d13-9c71-4d68c73ed040"
    },
    "_:id74": {
      "prov:collection": "id:_88e9a099-e5d4-45f9-8402-c8082168a6f0",
      "prov:entity": "id:_6815d3c5-fa14-4153-befe-a5fddc285b06"
    },
    "_:id75": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:_5226c081-e3dc-4963-987b-92142bd75102"
    },
    "_:id76": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:f30572d8-60e4-4221-80a7-cb76e1007e9a"
    },
    "_:id77": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:a1aa3cbf-8435-4f94-aeb6-110922551843"
    },
    "_:id78": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:_2a95bd87-116b-42f4-8525-428de8743778"
    },
    "_:id79": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:bde07acc-95a9-46f6-be09-6467fa7bd8b8"
    },
    "_:id80": {
      "prov:collection": "id:_541c0738-ac5c-4a35-b592-a3cbc87246f1",
      "prov:entity": "id:_6d234b31-69fb-4949-b096-924f234097a1"
    },
    "_:id81": {
      "prov:collection": "id:_1b6185c0-b83d-431b-a2ba-7c2b026b1823",
      "prov:entity": "id:_5ec5c130-692c-48d5-9cef-be41cec00d11"
    },
    "_:id82": {
      "prov:collection": "id:_1b6185c0-b83d-431b-a2ba-7c2b026b1823",
      "prov:entity": "id:_9c60ce13-37d4-4dd2-98f5-d1c3bea1f304"
    },
    "_:id83": {
      "prov:collection": "id:c14eb1fb-b860-4cfb-ba2c-c9f2f4f5d4e5",
      "prov:entity": "id:ef9384d4-880f-4398-9e10-1bce1d54e51e"
    },
    "_:id84": {
      "prov:collection": "id:c14eb1fb-b860-4cfb-ba2c-c9f2f4f5d4e5",
      "prov:entity": "id:_043749d9-938e-4aa4-b5ae-12fc699dbcc9"
    },
    "_:id85": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:_6a99e0ba-c671-4471-aa33-4cc523e0f428"
    },
    "_:id86": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:_64c45605-d8a9-4a56-929d-47dcad5543f1"
    },
    "_:id87": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:b557ccae-b5e3-43ce-bc06-f39d3e12f67f"
    },
    "_:id88": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:f55d0d44-4cb4-4cd2-a336-7bac9e265583"
    },
    "_:id89": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:c8dbab29-6641-40d9-b5c1-626872f5337d"
    },
    "_:id90": {
      "prov:collection": "id:_79e5fa0b-4998-46da-bbe8-920533c7940b",
      "prov:entity": "id:_9718f0ee-b250-4d33-a6df-4b8ad72bf150"
    },
    "_:id91": {
      "prov:collection": "id:a326f7d5-60b5-4b9d-802f-58f2411c993e",
      "prov:entity": "id:_5ec5c130-692c-48d5-9cef-be41cec00d11"
    },
    "_:id92": {
      "prov:collection": "id:a326f7d5-60b5-4b9d-802f-58f2411c993e",
      "prov:entity": "id:_9c60ce13-37d4-4dd2-98f5-d1c3bea1f304"
    },
    "_:id93": {
      "prov:collection": "id:_96f693e2-3eac-4a04-8887-7285b7605f49",
      "prov:entity": "id:ef9384d4-880f-4398-9e10-1bce1d54e51e"
    },
    "_:id94": {
      "prov:collection": "id:_96f693e2-3eac-4a04-8887-7285b7605f49",
      "prov:entity": "id:_043749d9-938e-4aa4-b5ae-12fc699dbcc9"
    }
  },
  "wasEndedBy": {
    "_:id95": {
      "prov:activity": "id:_53f5a04e-b531-466d-81be-62c34a1431ba",
      "prov:ender": "id:d57aaff6-a93f-4927-a2d8-112beb358d4d",
      "prov:time": "2026-01-15T16:46:11.419318"
    }
  }
}
```

## Schema

```yaml
$schema: https://json-schema.org/draft/2020-12/schema
title: W3C PROV-JSON
description: Structural constraints for the W3C PROV-JSON serialization. PROV-JSON
  groups records **by relation/record type** at the top level (`entity`, `activity`,
  `agent`, `wasGeneratedBy`, ...), each mapping an identifier to a flat attribute
  map. Unlike the OGC PROV Chain JSON representation (`ogc.ogc-utils.prov`), which
  supports *nesting* one record inside another (its single-object form) as well as
  a flat array of `id`/`provType`-tagged records (its array form), PROV-JSON never
  embeds one record's full attribute map inside another record, in either of OGC's
  two styles - relations always reference other records by bare identifier (a string,
  or an array of strings), never by an inline nested object.
type: object
properties:
  prefix:
    type: object
    additionalProperties:
      type: string
  bundle:
    description: Named sub-graphs (a distinct PROV-DM concept, not "nesting" in the
      OGC PROV Chain sense). Each bundle's own content follows the same record/relation-type-keyed
      shape as the top-level document, but is intentionally not constrained recursively
      here to avoid unbounded schema recursion; see the `$defs/record` constraint
      applied at the top level.
    type: object
    additionalProperties:
      type: object
patternProperties:
  ^(entity|activity|agent)$:
    type: object
    additionalProperties:
      $ref: '#/$defs/recordOrRecords'
  ? ^(wasGeneratedBy|used|wasInformedBy|wasStartedBy|wasEndedBy|wasInvalidatedBy|wasDerivedFrom|wasAttributedTo|wasAssociatedWith|actedOnBehalfOf|wasInfluencedBy|specializationOf|alternateOf|hadMember|mentionOf|wasPlanOf)$
  : type: object
    additionalProperties:
      $ref: '#/$defs/recordOrRecords'
additionalProperties: false
$defs:
  recordOrRecords:
    description: Either a single flat attribute map for this identifier, or an array
      of such maps (PROV-JSON allows multiple independent assertions to share the
      same identifier) - in both cases, never a nested object embedding another record's
      own attribute map.
    oneOf:
    - $ref: '#/$defs/record'
    - type: array
      items:
        $ref: '#/$defs/record'
  record:
    description: 'A single PROV-JSON record''s flat attribute map. Every attribute
      value must be a literal (string/number/boolean), a typed-value object (`{"$":
      ..., "type": ...}`), or an array of these - never a nested object embedding
      another record''s own attribute map (that is the OGC PROV Chain "object" form''s
      mechanism, not PROV-JSON''s).'
    type: object
    additionalProperties:
      $ref: '#/$defs/value'
  value:
    oneOf:
    - type:
      - string
      - number
      - boolean
    - type: array
      items:
        $ref: '#/$defs/value'
    - type: object
      description: A PROV-JSON typed/qualified value wrapper - not a nested record.
      properties:
        $:
          description: The literal value or identifier reference.
        type:
          type: string
        lang:
          type: string
      required:
      - $
      additionalProperties: false
x-bblocks-metadata:
  itemIdentifier: ogc.ogc-utils.prov.w3c-prov-json
  register: https://ogcincubator.github.io/bblocks-prov-jsonld-alt/build/register.json
  version: '0.1'
  dateOfLastChange: '2026-09-11'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-prov-jsonld-alt/build/annotated/ogc-utils/prov/w3c-prov-json/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-prov-jsonld-alt/build/annotated/ogc-utils/prov/w3c-prov-json/schema.yaml)

## Sources

* [PROV-JSON: JSON representation for the PROV Data Model](https://www.w3.org/submissions/prov-json/)
* [OGC API - Processes - Part 5: Provenance (registers `application/provenance+json`, with `application/json` as an accepted alias, for PROV-JSON)](https://docs.ogc.org/DRAFTS/26-038.html)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-prov-jsonld-alt](https://github.com/ogcincubator/bblocks-prov-jsonld-alt)
* Path: `_sources/prov/w3c-prov-json`

