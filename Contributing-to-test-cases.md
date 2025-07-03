## Folder structure

Test cases must be contributed to the `data` folder which has the following structure:

- `policy` - contains ODRL policies
- `requests` - contain request documents
- `sotw` - contain state of the world (sotw) documents
- `test_cases` - contain test cases

## Requirements

- Each test case contains at least a **policy** document, a **sotw** document and a **test_case** document. 
- Optionally a **request** document can be provided.
- For each provided document:
    - Write Turtle documents.
    - **Do not use blank nodes**.
    - Blank nodes should be translated into URI-s (e.g. UUID URIs as in `<urn:uuid:4129123f-d8a8-481e-87fc-aba6dda5b6a5>`).
    - This transformation of blank nodes is also called `grounding` the graph.

## Grounding

To ease the grounding of a Turtle document the `odrl-test-utils` package can be installed:

```
npm install odrl-test-utils -g
```

To show the grounded version of a `path/to/file.ttl` use:

```
npx odrl-test-utils ground path/to/file.ttl
```

To overwrite the file with the grounded version use:

```
npx odrl-test-utils ground -x path/to/file.ttl
```
