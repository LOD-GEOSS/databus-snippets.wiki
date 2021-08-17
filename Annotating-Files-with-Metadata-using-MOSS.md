# Annotating Databus Files with additional Metadata

During the deploy process files get only annotated with minimal metadata, e.g. about the author, the license and specific data information like the shasum. To allow more extensive metadata about the content, the Databus MOSS was introduced.
The MOSS (Metadata Overlay Search System) allows the annotation of files (identified by their Databus File Identifier DFI) with simple resources and the search for those. Additionally you can submit (nearly) arbitrarily large graphs of Metadata to a certain Databus File. This page is a step by step tutorial how to achieve that.

## Annotating a simple resource tag (URI)

At the [annotation page](https://moss.tools.dbpedia.org/annotate) any DFI can be annotated with different classes. The page contains a search based on multiple ontologies to find a fitting class for the data. To annotate a certain DFI just paste it into the left text field and search on the right field for a fitting class. Note that a click on the refresh button will show you what classes the file is currently annotated with. To make use of that annotation just head over to the [search page](https://moss.tools.dbpedia.org/search) and search for a class (similar to the annotation page) and add it to the list. To search for annotations select *Annotation* instead of *VOID* in *Search Type* and hit search. This will return the file you just annotated.

## Annotating a RDF graph

### Step 1: Generating the Metadata

Even though it is possible to submit metadata as raw JSON (MOSS transforms it to RDF), it is not recommended and instead JSON should be transformed to JSON-LD. For this a [JSON-LD context](https://github.com/LOD-GEOSS/databus-snippets/blob/master/oep_metadata/context.jsonld) was written for the OEP metadata format. With a few simple steps (see [this commit](https://github.com/LOD-GEOSS/databus-snippets/commit/53a401ffe438e9e8b0d825d65ff7245c47347d7e#diff-0515710b4c7454e976a4ef91598215bc76a5f158dc2ca88dea71154c204912e0)) and with the help of the context the JSON metadata can be transformed to JSON-LD and therefor to RDF. A helpful tool to understand whats happening is the [JSON-LD playground](https://json-ld.org/playground/).

### Step 2: Submitting the Metadata

The first thing to do here is to get the File identifier for the Databus File. This URI can be found on an version page (example) by clicking on **List** or by copying the URI of the Download button next to the file.
Then the Metadata content generated in **Step 1** can be copied to the large textfield at the [MOSS submission page](https://moss.tools.dbpedia.org/submit-data) while the one line will hold the Databus File Identifier (Note that a click on the refresh button will show you the RDF content available for the given identifier). A click on submit will finish the process and show you whether it had worked or not.