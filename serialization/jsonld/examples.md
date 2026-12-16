# SPDX 3 JSON Serialization Examples

## Agents

- [Agent1](examples/agent1.json)
- [Organization1](examples/org1.json)
- [Person1 with minimal CreationInfo](examples/person1.json)
- [Person2 with full CreationInfo](examples/person2.json)

### Invalid example

- [Person3](examples/person3.json) fails SPDX 3.0 JSON Schema validation because
  it omits the required `creationInfo` property.

## Annotations

- [Annotation1](examples/annotation1.json)

## Artifacts

- [File1](examples/file1.json)
- [Package1](examples/package1.json)

## Collections

- [Sbom1 with two Files](examples/sbom1.json)

## Documents

- [SpdxDocument1 with two Files](examples/spdx_document1.json)
- [SpdxDocument2 with two Files](examples/spdx_document2.json) - all in the same payload
- [SpdxDocument3 with a Package that contains two Files](examples/spdx_document3.json) - all in the same payload
- [SpdxDocument4](examples/spdx_document4.json) - same as SpdxDocument3 but using the context to shorten URIs

## Relationships

- [Relationship1 with Package contains two Files](examples/spdx_document3.json)

## Tool

- [Tool1](examples/tool1.json)

## Full examples

- [Converted SPDX 3.0 document from SPDX 2.3 document](examples/converted_from_spdx_2.json)
  - converted from [this file](https://github.com/spdx/spdx-spec/blob/support/2.3.1/examples/SPDXJSONExample-v2.3.spdx.json)
