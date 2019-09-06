We export subsets of ENVO for users that need a slimmed down, but still logically sound version of the ontology.

Classes are added to these subsets by adding the `[in_subset](http://www.geneontology.org/formats/oboInOwl#inSubset)` annotation property with a tag corresponding the the slim name.

For example, all classes tagged with the "wwfBiome" tag will end up in the wwfBiome.owl subset in our /subsets/ release folder (staged in the envo/src/envo/subsets folder).

Adding new terms to an existing subset is just a question of adding the annotation property and tag.

Creating a new subset takes a little more, and is outlined below.


## Declare the Annotation Property

You'll need a new annotation property to be compatible with the OBO export. Look for where others are declared and add a new declaration for your subset:

```
Declaration(AnnotationProperty(<http://purl.obolibrary.org/obo/envo#[MY_SUBSET_TAG]>))
```

## Add Annotation Property

Once declared, it's time to define the AP:

```
# Annotation Property: <http://purl.obolibrary.org/obo/envo#[MY_SUBSET_TAG]> (<http://purl.obolibrary.org/obo/envo#[MY_SUBSET_TAG]>)

AnnotationAssertion(rdfs:comment <http://purl.obolibrary.org/obo/envo#[MY_SUBSET_TAG]> "[MY_SUBSET_TAG]"^^xsd:string)
SubAnnotationPropertyOf(<http://purl.obolibrary.org/obo/envo#[MY_SUBSET_TAG]> <http://www.geneontology.org/formats/oboInOwl#SubsetProperty>)
```

## Update SLIM list in Makefile

For the Make process to generate your subset, you'll need a new line in the section noted below. Notice that there's an OBO export derived from the OWL artifact:

```
# ----------------------------------------
# SLIMS
# ----------------------------------------
# These all depend on envo-basic, which is the whole ontology (ie all classes), minus non-basic axioms (e.g. complex owl axioms, some relations)

# Update to use full ENVO graph, as other ontology terms may be included

subsets/[MY_SUBSET_TAG].owl: subsets/envo-basic.obo
	$(OWLTOOLS) $< --extract-ontology-subset --fill-gaps --subset [MY_SUBSET_TAG] --iri $(OBO)/envo/$@ -o $@
subsets/[MY_SUBSET_TAG].obo: subsets/[MY_SUBSET_TAG].owl
	$(OWLTOOLS) $< -o -f obo $@
```