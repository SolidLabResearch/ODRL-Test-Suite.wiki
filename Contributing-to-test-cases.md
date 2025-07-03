## Folder Structure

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

## Requirements for Test Case Files

In the examples below we assume that a grounder is used to transform the blank nodes in the examples.

### Requirements for the Policy File

- Each policy file should contain **one** `odrl:Set` instance.
- This instance should contain an `odrl:description` property that explains the policy in plain language.

Example policy:

```(turtle)
@prefix odrl: <http://www.w3.org/ns/odrl/2/>.
@prefix ex: <http://example.org/>.

<> a odrl:Set;
    odrl:description "Alice is allowed to read resouce X";
    odrl:permission [
       a odrl:Permission;
       odrl:assignee ex:alice;
       odrl:action odrl:read;
       odrl:target ex:resourceX
    ].
```

### Requirements for the Request File

- Each request file should contain **one** `odrl:Request` instance.
- This instance should contain a `dct:description` property that exaplins the request in plain language.
- This instance typically requests the *permission* of *assignee* to do an *action* on a particular *target*.

Example request:

```(turtle)
@prefix odrl: <http://www.w3.org/ns/odrl/2/>.
@prefix ex: <http://example.org/>.

@prefix dct: <http://purl.org/dc/terms/>.

<> a odrl:Request;
    dct:description "<changeme> description";
    odrl:permission [
       a odrl:Permission;
       odrl:assignee ex:alice;
       odrl:action odrl:read;
       odrl:target ex:resourceX
    ].
```

### Requirements for the Sotw file

### Requirements for the Test Case File
