# Overview

This page provides details on authoring and managing WCMP 2.0 schemas.

# JSON Schema

[JSON Schema](https://json-schema.org) provides a JSON dialect to create annotated
schema definitions in support of JSON document validation (similar to what W3C XML Schema
is to validation XML documents).  A JSON Schema document is simply JSON with a specific
grammar/dialect.

The [specification](https://json-schema.org/specification.html) provides the rules
and structure of crafting a JSON Schema document.  In addition, the [learning resources](https://json-schema.org/learn)
section provides examples and guides on becoming more familiar with JSON Schema.

## YAML

[YAML](https://yaml.org) YAML is a superset of JSON and, when decoded, has similar
representations as JSON.  For example, in Python, parsing YAML or JSON results in
a Python native dictionary data type.

YAML is typically easier to author (less verbose/quoting/brackets), for example:

JSON example:
```json
{
    "data": {
        "foo": "bar"
    }
}
```

YAML example:
```yaml
data:
    foo: bar
```

Given that YAML is typically easier to author, there exist many JSON schema documents
authored as YAML.  This is typical in OpenAPI document definitions and associated
tooling (i.e. Swagger).  Creating JSON Schema documents as YAML provides an easier
management workflow, as well as the ability to serialize YAML to JSON for official
publications of JSON Schemas as required.  Organizations may also choose to simply
publish the JSON Schema as YAML (i.e. this is common practice in [OGC API](https://ogcapi.ogc.org) specifications).

# Schema examples
## Standards
- OGC API - Features schemas: https://github.com/opengeospatial/ogcapi-features/tree/master/core/openapi/schemas
- OGC API - Records schemas: https://github.com/opengeospatial/ogcapi-records/tree/master/core/openapi/schemas
## Software
- pygeometa schemas: https://github.com/geopython/pygeometa/blob/master/pygeometa/schemas/mcf/core.yml


# Development workflow

There exist numerous toolkits for working with JSON Schema and YAML in a variety of
programming languages.  Contributors are free to use tools of their choice/preference,
however given the significant use of [Python](https://python.org) in
WMO projects, we will use Python tools to help demonstrate JSON Schema management for
WCMP 2.0.

## Tools

The following tools need to be installed before setting up a validation environment:

- [Git](https://git-scm.com)
- [Python](https://python.org)
- [pip](https://pip.pypa.io)

## Installation

```bash
## install dependencies
# install fork of python-jsonschema with local fix to support remote YAML references
# ref: https://github.com/python-jsonschema/jsonschema/pull/754
pip install https://github.com/tomkralidis/jsonschema/archive/ref-yaml.zip

# install YAML
pip install pyyaml

# git clone the wcmp2 GitHub repository
git clone https://github.com/wmo-im/wcmp2.git
```

## Workflow

```bash
# validate an instance document against the schema
python3 tools/validate.py /path/to/sample/wcmp-file.json schema/wcmpRecordGeoJSON.yaml
```

## Other tools

- [Stoplight Studio](https://stoplight.io/studio) (free and open source): a full GUI environment (web-based on desktop) for designing schemas, models and APIs (JSON/YAML/OpenAPI).
