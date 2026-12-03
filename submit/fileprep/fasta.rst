.. _submitted-fasta-header-format:

====================================
FASTA Format and Header Requirements
====================================

This guide describes structured headers in FASTA files submitted to ENA for
genome and transcriptome assemblies. The header records metadata for each
sequence.

Prepare the FASTA file
======================

Prepare a FASTA file consisting of sequences and compress it with gzip, for
example ``genome.fasta.gz``. Each entry starts with a header on one line,
followed by the nucleotide sequence.

Use valid nucleotide characters and keep whitespace out of the sequence
itself. Keep each sequence on one line to follow the currently published
assembly file requirements. Requirements such as minimum sequence length
and gap handling depend on your submission type; consult the
:doc:`genome <../assembly/genome>` or
:doc:`transcriptome <../assembly/transcriptome>` submission guide.

.. _fasta-header-syntax:

Header syntax
=============

Use this structure for each header:

.. code-block:: text

   >ID | {"description":"Sequence description","molecule_type":"genomic DNA","topology":"linear"}

The header contains:

* ``>`` to mark the start of an entry.
* A sequence ID that is unique within the submission.
* ``|`` to separate the ID from the metadata.
* A JSON object containing the metadata as key-value pairs.

Please follow these format guidelines:

* Keep the entire header, including the JSON object, on a single line. The
  complete line, including ``>``, the sequence ID, ``|`` and the JSON, must
  be at most 4096 characters.
* Write keys and string values in double quotes, separate each key from its
  value with a colon, and separate pairs with commas.
* Keys can appear in any order.
* Use the lowercase key names and underscores shown in this guide. For
  quotes or backslashes within a string, use JSON escaping: ``\"`` and
  ``\\`` respectively.

.. note::

   The sequence ID is the identifier before ``|``. For example, the
   sequence ID in the header above is ``ID``. Use this ID consistently in
   any companion files that refer to the sequence; see
   :doc:`Accepted Genome Assembly Data Formats <assembly>`.

.. _fasta-sequence-id-rules:

Sequence ID rules
=================

A sequence ID is required for every FASTA entry and must be unique within
the submission. Use the identifier before the ``|`` separator consistently
in companion files that refer to the submitted sequence.

* The sequence ID must be no longer than 50 characters.
* Do not use spaces, tabs or any other whitespace; ``[`` or ``]``; ``|``;
  or a double quote (``"``) in the ID. The pipe (``|``) marks where the ID
  ends and the JSON begins.
* Use ASCII characters only. Non-ASCII characters, such as accented
  letters, are not rejected; each is silently replaced with ``?``, so the
  stored ID will differ from the ID you submitted.

For GFF3 annotation of accessioned sequences, use the corresponding
sequence accession and version as described in
:doc:`How to submit GFF3 annotation <../gff3>`.

.. _fasta-header-fields:

Header fields
=============

The three core fields are required in every structured header. The three
chromosome fields are conditional: their combination determines whether a
sequence is classified as a contig sequence, an unlocalised sequence or a
chromosome.

.. list-table::
   :header-rows: 1
   :widths: 23 15 62

   * - Field
     - Requirement
     - Value
   * - ``description``
     - Required
     - Free text describing the sequence. Use ASCII only; each non-ASCII
       character is replaced with ``?``.
   * - ``molecule_type``
     - Required
     - A controlled molecule type; see :ref:`fasta-accepted-values`.
   * - ``topology``
     - Required
     - ``linear`` or ``circular``, written in lowercase.
   * - ``chromosome_name``
     - Conditional
     - The name of the chromosome, plasmid or organelle. Required for
       chromosome and unlocalised sequences; see
       :ref:`fasta-chromosome-name-rules`.
   * - ``chromosome_type``
     - Conditional
     - A controlled chromosome type; see :ref:`fasta-accepted-values`.
       Required only for chromosome sequences; see
       :ref:`fasta-chromosome-name-rules`.
   * - ``chromosome_location``
     - Conditional
     - A controlled cellular or organelle location; see
       :ref:`fasta-accepted-values`. Required only for chromosome
       sequences; see :ref:`fasta-chromosome-name-rules`.

.. _fasta-accepted-values:

Accepted values
===============

The following table lists accepted vocabulary for the header terms.
Please use the spelling and capitalisation as shown here.

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Key
     - Accepted values
   * - ``molecule_type`` (genome assemblies)
     - ``genomic DNA``, ``genomic RNA``, ``viral cRNA``
   * - ``molecule_type`` (other sequences)
     - ``genomic DNA``, ``genomic RNA``, ``mRNA``, ``tRNA``, ``rRNA``,
       ``other RNA``, ``other DNA``, ``transcribed RNA``, ``viral cRNA``,
       ``unassigned DNA``, ``unassigned RNA``
   * - ``chromosome_type``
     - ``chromosome``, ``plasmid``, ``linkage_group``, ``monopartite``,
       ``segmented``, ``multipartite``
   * - ``chromosome_location``
     - ``Apicoplast``, ``Chloroplast``, ``Chromatophore``, ``Chromoplast``,
       ``Cyanelle``, ``Cytoplasm``, ``Hydrogenosome``, ``Kinetoplast``,
       ``Leucoplast``, ``Macronuclear``, ``Mitochondrion``, ``Nucleomorph``,
       ``Nucleus``, ``Phage``, ``Plastid``, ``Prophage``, ``Proplastid``,
       ``Proviral``, ``Virion``, ``Viroid``

.. _fasta-chromosome-name-rules:

Chromosome name rules
=====================

.. list-table::
   :header-rows: 1
   :widths: 23 77

   * - Rule
     - Description
   * - Pattern
     - Match the pattern ``^[A-Za-z0-9][A-Za-z0-9_.-]*$``.
   * - Length
     - At most 32 characters.
   * - Uniqueness
     - Unique within the submission.
   * - Automatic clean-up
     - Strips whitespace and chr/chrom/chromosome/linkage group/plasmid,
       and replaces ``\``, ``/``, ``|``, ``=`` and ``;`` with ``_``.
   * - Reserved words
     - Rejects names containing chr, chrm, chrom, chromosome, linkage group,
       linkage-group or linkage_group. Also rejects plasmid unless it is
       part of megaplasmid.
   * - Unassigned names
     - For type ``chromosome`` or ``linkage_group`` only: rejects ``0``,
       or a name containing unknown, un or unk as a separate word.
   * - Plasmid names
     - For type ``plasmid``: the name must start with lowercase ``p``, be
       ``unnamed`` or ``unnamedN``, or be a historical name: ``F``, ``R1``,
       ``RP4``, ``ColE1``, ``Ti``, ``Ri`` or ``megaplasmid``.

.. _fasta-sequence-classification:

Sequence classification
=======================

ENA uses the presence of the three chromosome fields to classify each
sequence. The table shows all eight combinations. "Absent" means the key
is omitted from the JSON object.

.. list-table::
   :header-rows: 1
   :widths: 25 25 25 25

   * - ``chromosome_name``
     - ``chromosome_type``
     - ``chromosome_location``
     - Result
   * - Absent
     - Absent
     - Absent
     - Contig sequence
   * - Present
     - Absent
     - Absent
     - Unlocalised sequence
   * - Present
     - Present
     - Present
     - Chromosome
   * - Absent
     - Present
     - Absent
     - Validation error
   * - Absent
     - Absent
     - Present
     - Validation error
   * - Absent
     - Present
     - Present
     - Validation error
   * - Present
     - Absent
     - Present
     - Validation error
   * - Present
     - Present
     - Absent
     - Validation error

.. _fasta-header-examples:

Examples
========

These examples show header syntax only. Add the corresponding nucleotide
sequence on the next line and follow the validation rules for your
submission type.

.. tabs::

   .. tab:: Contig sequence

      Omit all three chromosome fields.

      .. code-block:: text

         >contig1 | {"description":"Unplaced genomic contig","molecule_type":"genomic DNA","topology":"linear"}

   .. tab:: Unlocalised sequence

      Provide the chromosome name and omit the other two chromosome fields.

      .. code-block:: text

         >contig2 | {"description":"Unlocalised sequence assigned to chromosome 1","molecule_type":"genomic DNA","topology":"linear","chromosome_name":"1"}

   .. tab:: Chromosome

      Provide all three chromosome fields.

      .. code-block:: text

         >seq1 | {"description":"Nuclear chromosome 1","molecule_type":"genomic DNA","topology":"linear","chromosome_name":"1","chromosome_type":"chromosome","chromosome_location":"Nucleus"}

   .. tab:: Plasmid

      Provide all three chromosome fields, using ``chromosome_type`` as
      ``plasmid``.

      .. code-block:: text

         >seqP1 | {"description":"Circular plasmid pABC","molecule_type":"genomic DNA","topology":"circular","chromosome_name":"pABC","chromosome_type":"plasmid","chromosome_location":"Cytoplasm"}

   .. tab:: Transcript

      For an mRNA sequence, use ``mRNA`` as the ``molecule_type``.

      .. code-block:: text

         >transcript1 | {"description":"Assembled transcript","molecule_type":"mRNA","topology":"linear"}

.. _fasta-validate-and-submit:

Validate and submit
===================

Register the study and sample for your submission. Validate your files
with Webin-CLI and resolve any reported errors before submitting. Use
``-context genome`` for genome assemblies or ``-context transcriptome``
for transcriptome assemblies.

The examples below use ``-context genome``. For a transcriptome assembly,
replace it with ``-context transcriptome``. Replace the credential
placeholders and adjust input and output paths as needed.

.. tabs::

   .. tab:: Validate

      .. code-block:: bash

         java -jar webin-cli-11.0.0.jar \
           -context genome \
           -manifest manifest.txt \
           -username "<WEBIN_USERNAME>" \
           -password "<WEBIN_PASSWORD>" \
           -outputDir output \
           -validate

   .. tab:: Submit

      .. code-block:: bash

         java -jar webin-cli-11.0.0.jar \
           -context genome \
           -manifest manifest.txt \
           -username "<WEBIN_USERNAME>" \
           -password "<WEBIN_PASSWORD>" \
           -outputDir output \
           -submit

See :doc:`Webin-CLI Submission <../general-guide/webin-cli>` for more
command syntax and validation reports.
