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

- Each request file should contain **one** `ex:Sotw` instance.
- This instance should include a `ex:includes` property with the subjects that should be part of the sotw.
- At least a `temp:currentTime` subject should be provided which contains as `dct:issued` a timestamp.

Example minimal sotw:

```(turtle)
@prefix ex: <http://example.org/>.
@prefix temp: <http://example.com/request/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.

<> a ex:Sotw;
    ex:includes temp:currentTime.

temp:currentTime dct:issued "2024-02-12T05:20:10.999Z"^^xsd:dateTime.
```

Example sotw with a some extra triples:


```(turtle)
@prefix ex: <http://example.org/>.
@prefix temp: <http://example.com/request/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.

<> a ex:Sotw;
    ex:includes temp:currentTime, ex:alice.

temp:currentTime dct:issued "2024-02-12T05:20:10.999Z"^^xsd:dateTime.

ex:alice a foaf:Person ;
   foaf:age 16.
```

- Optionally a sotw can include information about fulfilment status of duties.
   - This information needs to be provided using an instance of a PolicyReport.

Example sotw with a fulfilled duty:

```(turtle)
@prefix ex: <http://example.org/>.
@prefix temp: <http://example.com/request/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix report: <https://w3id.org/force/compliance-report#>.

<> a ex:Sotw;
    ex:includes temp:currentTime, _:report.

temp:currentTime dct:issued "2024-02-12T05:20:10.999Z"^^xsd:dateTime.

_:report a report:PolicyReport;
    report:policy <urn:uuid:5aa7f98c-65e0-4ff2-9846-40203203a58a>;
    report:ruleReport[
       a report:DutyReport;
       report:attemptState report:Attempted;
       report:rule <urn:uuid:a0b12cb7-d3a1-4953-86da-f59a597615d2>;
       report:performanceState report:Performed;
       report:deonticState report:Fulfilled
    ].
```

In this example:
   - `report:policy` has as object the grounded identifier of the policy file `odrl:Set` instance;
   - `report:rule` has as object the grounded identifier of the policy `odrl:Duty` instance.
  
Example sotw with a violated duty:

```(turtle)
@prefix ex: <http://example.org/>.
@prefix temp: <http://example.com/request/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix report: <https://w3id.org/force/compliance-report#>.

<> a ex:Sotw;
    ex:includes temp:currentTime, _:report.

temp:currentTime dct:issued "2024-02-12T05:20:10.999Z"^^xsd:dateTime.

_:report a report:PolicyReport;
    report:policy <urn:uuid:5aa7f98c-65e0-4ff2-9846-40203203a58a>;
    report:ruleReport[
       a report:DutyReport;
       report:attemptState report:Attempted;
       report:rule <urn:uuid:a0b12cb7-d3a1-4953-86da-f59a597615d2>;
       report:performanceState report:Unperformed;
       report:deonticState report:Violated.
    ].
```

Example sotw with an unset duty:

```(turtle)
@prefix ex: <http://example.org/>.
@prefix temp: <http://example.com/request/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix report: <https://w3id.org/force/compliance-report#>.

<> a ex:Sotw;
    ex:includes temp:currentTime, _:report.

temp:currentTime dct:issued "2024-02-12T05:20:10.999Z"^^xsd:dateTime.

_:report a report:PolicyReport;
    report:policy <urn:uuid:5aa7f98c-65e0-4ff2-9846-40203203a58a>;
    report:ruleReport[
       a report:DutyReport;
       report:attemptState report:Attempted;
       report:rule <urn:uuid:a0b12cb7-d3a1-4953-86da-f59a597615d2>;
       report:performanceState report:Unknown;
       report:deonticState report:NonSet.
    ].
```

### Requirements for the Test Case File
