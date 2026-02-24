# APY Specification Format

APY is a specification format designed to formally define Python APIs.

## Goals

APY has been designed with the following objectives:

- To be easy to read and write for both humans and programs, especially for Python programs.
- To describe Python APIs more formally than stubs, type annotations, docstrings, decorators or comments.
- To be Python-specific, building upon Python’s features, PEPs, conventions, and established practices.
- To remain minimal while being extensible.

## Format

The APY format is based on JSON or YAML, structured according to the JSON Schema defined
in [apy.schema.json](apy.schema.json).
For now, only the version `1.0.0` of the format exists, but future versions may be introduced as needed.

The format must always be syntactically valid and should be a sound representation of the API it describes.
However, it may only describe a subset of the API, such as only the public API. Therefore, validators should only check
for syntactic validity and not semantic validity, as some information may not be validated without the full context.
It is always the responsibility of the consumer of the APY format to ensure that the data they get is semantically
valid.

The APY format never makes sense on its own as it is always associated with existing Python code. However, it does
not store any information about which Python code it is associated with. This allows for flexibility in how the APY
format is generated and consumed. Therefore, the association with Python code can be established in several ways,
including but not limited to:

- By generating the APY format from Python code and using it directly.
- By placing it in a file alongside the Python code it describes.
- By placing it in a file that follows a naming convention that indicates which Python code it references.
- By embedding metadata that indicates which Python code it references.

## License

Licensed under either of

* Apache License, Version 2.0
  ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
* MIT license
  ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

## Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.
