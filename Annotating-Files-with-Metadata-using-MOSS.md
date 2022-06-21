# Annotating Databus Files with additional Metadata

During the deploy process files get only annotated with minimal metadata, e.g. about the author, the license and specific data information like the shasum. To allow more extensive metadata about the content, the Databus MOSS was introduced.
The MOSS (Metadata Overlay Search System) allows the annotation of files (identified by their Databus File Identifier DFI) and other Databus Entities, like Collection and Group, with simple resources and the search for those. Additionally you can submit (nearly) arbitrarily large graphs of Metadata to a certain Databus File. This page is a step by step tutorial how to achieve that.

## Annotating a simple resource tag (URI)

At the [annotation page](https://moss.tools.dbpedia.org/annotate) any DFI can be annotated with different classes. The page contains a search based on multiple ontologies to find a fitting class for the data. To annotate a certain DFI just paste it into the left text field and search on the right field for a fitting class. Note that a click on the refresh button will show you what classes the file is currently annotated with. To make use of that annotation just head over to the [search page](https://moss.tools.dbpedia.org/search) and search for a class (similar to the annotation page) and add it to the list. To search for annotations select *Annotation* instead of *VOID* in *Search Type* and hit search. This will return the file you just annotated.

## Annotating a RDF graph

### Step 1: Generating the Metadata

Even though it is possible to submit metadata as raw JSON (MOSS transforms it to RDF), it is not recommended and instead JSON should be transformed to JSON-LD. For this a [JSON-LD context](https://github.com/LOD-GEOSS/databus-snippets/blob/master/oep_metadata/context.jsonld) was written for the OEP metadata format. With a few simple steps (see [this commit](https://github.com/LOD-GEOSS/databus-snippets/commit/53a401ffe438e9e8b0d825d65ff7245c47347d7e#diff-0515710b4c7454e976a4ef91598215bc76a5f158dc2ca88dea71154c204912e0)) and with the help of the context the JSON metadata can be transformed to JSON-LD and therefor to RDF. A helpful tool to understand whats happening is the [JSON-LD playground](https://json-ld.org/playground/).

### Step 2: Submitting the Metadata

#### Step 2A: Doing it manually

The first thing to do here is to get the File identifier for the Databus File. This URI can be found on an version page (example) by clicking on **List** or by copying the URI of the Download button next to the file.
Then the Metadata content generated in **Step 1** can be copied to the large textfield at the [MOSS submission page](https://moss.tools.dbpedia.org/submit-data) while the one line will hold the Databus File Identifier (Note that a click on the refresh button will show you the RDF content available for the given identifier). A click on submit will finish the process and show you whether it had worked or not.

#### Step 2B: Submission via API

**Note**: It could be that these URIs change a bit, so make sure to check this wiki again if something stops working.

The same process can be automated via API PUT request: Needed are the `Databus Identifier` (File, Collection, Group etc.) [percent encoded](https://meyerweb.com/eric/tools/dencoder/) and the Metadata Content as RDF. Generally this API can be called with any programming language, but here I will show how to do it with `curl` and `python3`:

**curl**

This assumes that the metadata is written in a file wit the path `./metadata.jsonld`. Furthermore the Content-Type Header must be set according to the RDF format, so in this case for JSON-LD `application/ld+json`.
```bash
curl -X PUT "http://moss.tools.dbpedia.org/annotation-api-demo/submit?id=https%3A%2F%2Fenergy.databus.dbpedia.org%2Fdenis%2Fcollections%2Fexample-collection" -H "Content-Type: application/ld+json" --upload-file metadata.jsonld
```

**python3**

```python
import requests
from urllib.parse import quote

# it is assumed that the data is present as a python dict (or list)
metadata = {}

# the identifier to annotate
databus_identifier = "https://energy.databus.dbpedia.org/denis/collections/example-collection"

# generate the URI for the request with the encoded identifier
api_uri = f"http://moss.tools.dbpedia.org/annotation-api-demo/submit?id={quote(databus_identifier)}"

requests.put(api_uri, headers={"Content-Type": "application/ld+json"}, json=metadata)

```


### Step 3: Accessing the Metadata

The metadata can then be accessed using the Databus Mods [SPARQL endpoint](https://mods.tools.dbpedia.org/sparql). A simple query using the DFI to retrieve all the triples would be:
```
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>


SELECT DISTINCT ?s ?p ?o WHERE {
  
  GRAPH ?g {
    ?s ?p ?o .
    ?activity a <http://mods.tools.dbpedia.org/ns/demo#ApiDemoMod>; 
       prov:used <$DFI> .
  }
} 
```
A working example for this can be found [here](https://databus.dbpedia.org/yasgui/#query=PREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0APREFIX+dataid%3A+%3Chttp%3A%2F%2Fdataid.dbpedia.org%2Fns%2Fcore%23%3E%0APREFIX+dct%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+dcat%3A+++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fdcat%23%3E%0APREFIX+db%3A+++++%3Chttps%3A%2F%2Fdatabus.dbpedia.org%2F%3E%0APREFIX+rdf%3A++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+rdfs%3A+++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+csvw%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fcsvw%23%3E%0APREFIX+oeo%3A+%3Chttp%3A%2F%2Fopenenergy-platform.org%2Fontology%2Foeo%2F%3E%0APREFIX+obo%3A+%3Chttp%3A%2F%2Fpurl.obolibrary.org%2Fobo%2F%3E%0A%0ASELECT+DISTINCT+%3Fs+%3Fp+%3Fo+WHERE+%7B%0A++%0A++GRAPH+%3Fg+%7B%0A++++%3Fs+%3Fp+%3Fo+.%0A++++%3Factivity+a+%3Chttp%3A%2F%2Fmods.tools.dbpedia.org%2Fns%2Fdemo%23ApiDemoMod%3E%3B+%0A+++++++prov%3Aused+%3Chttps%3A%2F%2Fdatabus.dbpedia.org%2Fdenis%2Flod-geoss-example%2Fapi-example%2F2021-06-22%2Fapi-example_type%3DturbineData.json%3E+.%0A++%7D%0A%7D+&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fmods.tools.dbpedia.org%2Fsparql&requestMethod=POST&tabTitle=LOD_GEOSS_metadata_colums&headers=%7B%7D&outputFormat=table), another more usable example is a query retrieving [all the column information of a table](https://databus.dbpedia.org/yasgui/#query=PREFIX+dataid%3A+%3Chttp%3A%2F%2Fdataid.dbpedia.org%2Fns%2Fcore%23%3E%0APREFIX+dct%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+dcat%3A+++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fdcat%23%3E%0APREFIX+db%3A+++++%3Chttps%3A%2F%2Fdatabus.dbpedia.org%2F%3E%0APREFIX+rdf%3A++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0APREFIX+rdfs%3A+++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX+csvw%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fcsvw%23%3E%0APREFIX+oeo%3A+%3Chttp%3A%2F%2Fopenenergy-platform.org%2Fontology%2Foeo%2F%3E%0APREFIX+obo%3A+%3Chttp%3A%2F%2Fpurl.obolibrary.org%2Fobo%2F%3E%0APREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0A%0ASELECT+DISTINCT+%3Flabel+%3Fdescription+%3Funit+%3Fdatatype+%3Fabout+WHERE+%7B%0A++%3Fdfi+csvw%3Atable%2Fcsvw%3AtableSchema+%3FtableSchema+.%0A++%3FtableSchema+csvw%3Acolumn+%3Fcol+.%0A++%3Fcol+rdfs%3Alabel+%3Flabel+.%0A++%3Fcol+oeo%3AOEO_00040010+%3Funit+.%0A++%3Fcol+dct%3Adescription+%3Fdescription+.%0A++%3Fcol+csvw%3Adatatype+%3Fdatatype+.%0A++OPTIONAL+%7B+%3Fcol+obo%3AIAO_0000136+%3Fabout+.+%7D%0A++%3Factivity+a+%3Chttp%3A%2F%2Fmods.tools.dbpedia.org%2Fns%2Fdemo%23ApiDemoMod%3E%3B+%0A+++++++prov%3Aused+%3Chttps%3A%2F%2Fdatabus.dbpedia.org%2Fdenis%2Flod-geoss-example%2Fapi-example%2F2021-06-22%2Fapi-example_type%3DturbineData.json%3E+.%0A%7D+&contentTypeConstruct=text%2Fturtle&contentTypeSelect=application%2Fsparql-results%2Bjson&endpoint=https%3A%2F%2Fmods.tools.dbpedia.org%2Fsparql&requestMethod=POST&tabTitle=LOD_GEOSS_metadata_colums&headers=%7B%7D&outputFormat=table).


### Step 3.1: Searching the Metadata by String

It is also possible to search the Mods SPARQL Endpoint for searching a certain String in the data, check out the query below for an example (searches for the term wind). 

```
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs:   <http://www.w3.org/2000/01/rdf-schema#>


SELECT DISTINCT ?di ?p ?o WHERE {
  
  GRAPH ?g {
    ?s ?p ?o .
    filter contains(lcase(str(?o)), "wind")
    ?activity a <http://mods.tools.dbpedia.org/ns/demo#ApiDemoMod>; 
       prov:used ?di .
  }
} 
```