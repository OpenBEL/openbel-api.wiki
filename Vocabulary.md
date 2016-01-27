## Vocabulary

### BEL Statement
A BEL Statement is an expression that represents knowledge of the existence of biological entities and relationships between them that are known to be observed within a particular experiment context (i.e. [Experiment Context]), based on some source of prior knowledge such as a scientific publication or newly generated experimental data.

### Namespace
A set of biological identifiers that are curated and maintained by an organization. An example of a namespace is the [Gene Ontology][Gene Ontology] or [HGNC][HGNC] database. These biological identifiers are referenced within a BEL Statement.

Examples: `p(HGNC:AKT1) => bp(GO:"apoptotic process")`
- References the *AKT1* gene symbol from the *HGNC* database.
- References the *apoptotic process* process term from the *GO* database.

### Annotation
A name/value property that expresses knowledge about an aspect of a Nanopub. You can apply an annotation to the [Experiment Context] or [Metadata] of a Nanopub.

Examples: Given the BEL statement `p(HGNC:XRCC5,pmod(R)) => cat(p(HGNC:WRN))`
- We can apply an *Ncbi Taxonomy* annotation value of *Homo sapiens* to the [Experiment Context] section of the Nanopub.
- We can apply a *Curation Method* annotation value of *Text Mining* to the [Metadata] section of the Nanopub.

### Asserted Nanopubs

### Derived BEL nanopubs

### BKN - BEL Knowledge Network
Pronounced like 'beacon', this is a BEL graph or network composed of both asserted BEL nanopubs (Evidences) as well as derived BEL nanopubs.  






### Evidence
A biological interaction curated from scientific literature. It is comprised of five parts.

##### Citation
The identification for the scientific literature where the interaction was stated.
##### BEL Statement
The biological interaction curated from the Citation.
##### Summary text
The text (i.e. quotation) within the Citation that supports the BEL Statement.
##### Experiment Context
The biological context within the experiment where the BEL Statement was observed. For example if the experiment sample was a biopsy on Human, Lung tissue then you might provide Ncbi Taxonomy: Homo sapiens and Uberon: lung epithelium.
##### Metadata
Additional data about this Evidence that is not part of the experiment (i.e. in Experiment Context). For example the evidence's Reviewer, Create Date, or Reviewed Date would be considered metadata.
##### References
The annotation and namespace sources used in the BEL Statement, Experiment Context, and Metadata. For example Ncbi Taxonomy may refer to an annotation identified by the URI http://www.openbel.org/bel/namespace/ncbi-taxonomy.

### Document
A file containing a collection of Evidence with document metadata like Name, Description, and Version. The supported document formats are BEL script, XBEL, and JSON Evidence.

### Dataset
The representation of a BEL Document within the OpenBEL API. This provides access to document metadata as well as the collection of Evidence stored in the OpenBEL API that originate from the BEL Document.

### Expression
A string encoded in BEL that may represent a parameter (e.g. AKT1, GO:"apoptotic process"), term (e.g. bp(GO:"apoptotic process")), or statement (e.g. p(HGNC:AKT1) increases bp(GO:"apoptotic process")).

### Evidence Store
A database used for Evidence. It facilitates storage, filtering, and transformation of Evidence.

[Gene Ontology]: http://resource.belframework.org/belframework/20150611/namespace/go-biological-process.belns
[HGNC]:          http://resource.belframework.org/belframework/20150611/namespace/hgnc-human-genes.belns