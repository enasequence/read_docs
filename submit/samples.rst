=======================
How to Register Samples
=======================

Introduction
============

Before submitting most types of data to ENA, it is necessary to register samples.
Each sample represents a unit of biomaterial, typically associated with a single collection event,
which a sequencing library was produced from.

.. image:: images/metadata_model_sample.png
   :align: center

A different database sample should be registered for each real-life sample used in the sequencing project.
These samples give context to your data so it is important to ensure the metadata associated with them is as extensive
and accurate as possible.
In general, you should register one sample for each biological replicate, while technical replicates which used the
same real-world sample should be represented using a single ENA sample object.
Where multiple experiments were performed on the same sample, this should still only result in one database sample, as
the experimental details will be logged separately.

See `Sample Relationships And Groups <samples/relationships.html>`_ for guidance on virtual sample groups,
derived and equivalent samples, host-symbiont relationships and controls.


Checklists
----------

To ensure that each sample is registered with at least a minimum amount of metadata, ENA provides "Sample Checklists".
These provide a set of minimal attributes which you should provide for a given type of sample.

These checklists are developed in collaboration with different research communities to ensure that they are relevant
and realistic for their context.
Explore the full range of sample checklists `here <https://www.ebi.ac.uk/ena/browser/checklists>`_.
Note that each checklist provides a set of mandatory values which must always be provided, as well as recommended values
which should be provided wherever possible, and optional values which are suggested values not relevant to every case.
When registering a sample, it is important to choose the most relevant sample checklist available and provide the most
metadata possible.

.. note::
   If your sample metadata does not provide enough context for your data to be easily interpreted, you may be asked to
   update your samples.
   It is important to take time to choose the correct checklist and metadata when you first register your samples.

Choosing A Checklist
~~~~~~~~~~~~~~~~~~~~

Choose the checklist based on the **biological material, organism or environment your samples came from**, not on the
type of study or the sequencing you intend to perform.
There is no separate checklist for each study type: there is no dedicated 16S amplicon sheet, for example, and the
metadata you are asked for depends entirely on the checklist you select.

Browse the `full range of checklists <https://www.ebi.ac.uk/ena/browser/checklists>`_ and pick the most specific one
that fits.
Some examples:

- Faecal or gut metabarcoding samples taken from an animal host fit a **MIxS host-associated** checklist.
- A fungal isolate for targeted sequencing fits the **parasite-associated** checklist if the isolate is parasitic, and
  the general **microbe** checklist otherwise.
- Cultured microbial isolates, cell-line material, and whole-genome sequencing of museum or tissue-bank specimens
  frequently have no more specific checklist, and the **ENA default sample** checklist (ERC000011) is appropriate.

Use the **ENA default sample** checklist only where no more specific checklist applies.
If you are unsure which checklist fits, contact our `helpdesk <https://www.ebi.ac.uk/ena/browser/support>`_ with the
organism or environment your samples came from, and we can advise which checklist to use and which of your existing
metadata columns can be included as additional attributes.

Note that geographic location and collection date are mandatory for many checklists under ENA's
`spatio-temporal metadata standards <../faq/sample-metadata.html#what-spatiotemporal-metadata-is-mandatory>`_, in addition to the fields the checklist
itself requires.

Once your samples are registered, submit the associated data through the relevant route: the read submission templates
for sequencing reads, or Webin-CLI for targeted sequences and assemblies.

If you cannot provide a value for a mandatory field within a checklist, please use one of the
`INDSC accepted terms <samples/missing-values.html>`_ for missing value reporting.

.. note::
   From January 2025, the sample validation service will be replaced by validation via the `BioSamples Database (BSD) <https://www.ebi.ac.uk/biosamples/>`_.
   Samples will still be submitted and validated in the same manner as you previously have done; please see a
   `summary table here <samples/sample_checklist/sample_checklist_errors.md>`_ for the changes in the validation messages.
   Samples will still be accessible via the ENA Browser and API.

Taxonomy
--------

The most fundamental attribute to any sample is its taxonomic classification.
This must be a species-rank taxon from the NCBI Taxonomy database. Samples that are being registered for
non-environmental assemblies must have a `binomial <../faq/taxonomy.html#how-do-i-check-whether-a-taxon-can-be-used>`_ scientific name. Please also make sure you are familiar with
the `ENA's taxonomy services <../faq/taxonomy.html>`_ and use the correct taxonomy to describe your samples.

In particular, consider the `environmental taxonomy <../faq/taxonomy.html#what-taxonomy-should-i-use-for-environmental-samples>`_
options available to you when working with environmental samples.

If no appropriate taxon exists in the taxonomy database you can request the addition of one by creating a
`taxonomy request <../faq/taxonomy.html#how-do-i-request-a-new-taxon-name>`_.


Accessions
----------

Once your samples are registered you will receive two accession numbers for each sample.
The first starts with SAMEA and is called the BioSample accession.
The samples will also be assigned an alternative accession number that starts with ERS.
This accession number is called the ENA sample accession.

Always make a note of any accessions you receive as these are the unique identifiers for each
of your submissions to ENA.
You can always review your sample submissions within the interactive submission interface.


Submission Options
==================

Samples can be submitted one of two ways, using the Webin Portal interface or the programmatic interface.
For an overview of these, please see the `General Guide on Submitting to ENA <general-guide.html>`_.
Find specific advice on registering studies using your preferred method below:

.. toctree::
   :maxdepth: 1

   samples/interactive
   samples/programmatic
   samples/relationships
   samples/taxonomy-requests
