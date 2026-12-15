===============================
Sample Relationships And Groups
===============================

Sample relationships can describe group membership, the source of a derived sample, equivalent samples,
host-symbiont relationships or the use of controls. Use the attribute appropriate to the relationship you are recording.

Choosing A Relationship Attribute
=================================

.. list-table:: Sample relationship attributes
   :header-rows: 1
   :widths: 24 46 30

   * - Attribute
     - Relationship recorded
     - Accepted value format
   * - ``sample composed of``
     - The component samples represented by a virtual sample group.
     - Comma-separated list of component sample accessions.
   * - ``sample derived from``
     - The source samples or runs for derived samples, such as binned metagenomes and
       metagenome-assembled genomes (MAGs).
     - Follow the relevant checklist and submission guidance linked below for sample or run lists and ranges.
   * - ``sample same as``
     - A reference to an equivalent sample or samples.
     - A single sample accession or a comma-separated list of sample accessions.
   * - ``sample symbiont of``
     - A reference from the symbiont sample to its host sample. Record this attribute on the symbiont sample.
     - A single host sample accession.
   * - ``positive control of``
     - A reference from the positive-control sample to the sample or samples for which it was used.
     - A single sample accession, a comma-separated list of sample accessions, or an accession range.
   * - ``negative control of``
     - A reference from the negative-control sample to the sample or samples for which it was used.
     - A single sample accession, a comma-separated list of sample accessions, or an accession range.

For ``sample same as``, ``sample symbiont of``, ``positive control of`` and ``negative control of``, the referenced
samples must already be registered in INSDC.

Examples of the formats listed above are:

* **Single sample:** ``ERSxxxxxx``.
* **Comma-separated list:** ``ERSxxxxxx,ERSyyyyyy``.
* **Range:** ``ERSxxxxxx-ERSyyyyyy``.

These are placeholders; replace them with actual accessions. Use the format accepted for the attribute in the table.

For derived metagenomic samples, see `registering binned samples
<../assembly/metagenome/binned.html#registering-binned-samples>`_, `registering MAG samples
<../assembly/metagenome/mag.html#registering-mag-samples>`_ and the `co-assembly FAQ
<../../faq/assemblies-analyses.html#how-do-i-register-samples-for-co-assemblies>`_.


Registering A Virtual Sample Group
==================================

When a run, experiment or assembly represents multiple physical samples, you can register a virtual sample that
represents the group and reference that sample from the associated data submission.

1. Choose the closest applicable `sample checklist <../samples.html#checklists>`_ for the virtual sample.
   Include all attributes that the component samples have in common.
   Checklist requirements still apply; where a mandatory value cannot be provided, follow the
   `missing-value reporting guidance <missing-values.html>`_.

2. Add a sample description explaining that the sample is virtual and identifying the component samples.
   For example::

      This sample is a virtual sample representing <data or assembly type> from
      <number> physical samples of <organism or sample context>. It is composed of
      samples <ERSXXXXX1,ERSXXXXX2,ERSXXXXX3>.

   Adapt the description to your data. For a transcriptome assembly, describe it as a virtual sample representing
   a transcriptome assembly from the component physical samples.

3. Complete the ``sample composed of`` attribute with a comma-separated list of the component sample accessions,
   for example ``ERSXXXXX1,ERSXXXXX2,ERSXXXXX3``. Use the existing checklist field if it is available; otherwise add
   a custom field as described below.

4. After registering the virtual sample, use its accession when referencing the sample in the associated run,
   experiment or assembly submission.

Replace every placeholder, including any angle brackets, with the appropriate description, number and actual
component sample accessions.


Using The Webin Portal
======================

Follow the `interactive sample registration instructions <interactive.html>`_. When customising the checklist,
first check whether it already includes the relationship field you need, such as ``sample composed of``.
If it is available, use that existing field. If it is absent, use **Add custom field** to add a field with the exact
relationship name to your template spreadsheet.

In the row for the virtual sample, enter the component sample accessions in this column and include the virtual
sample description and shared metadata described above. Validate and submit the completed spreadsheet through
the Webin Portal.

For other sample relationships, enter the referenced sample accession or accessions in the appropriate
relationship field, using a format accepted for that attribute in the table above.


.. _sample-groups-programmatic:

Using Programmatic Submission
=============================

Follow the `programmatic sample registration instructions <programmatic.html>`_. Represent a relationship using
a ``SAMPLE_ATTRIBUTE`` block inside the sample's ``SAMPLE_ATTRIBUTES`` element. Use the exact relationship name
as the ``TAG`` and the referenced accession or accessions as the ``VALUE``, in a format accepted for that attribute.
For example, for a virtual sample group:

.. code-block:: xml

   <SAMPLE_ATTRIBUTE>
     <TAG>sample composed of</TAG>
     <VALUE>ERSXXXXX1,ERSXXXXX2,ERSXXXXX3</VALUE>
   </SAMPLE_ATTRIBUTE>

This is an attribute fragment, rather than a complete sample submission. Include the sample description,
shared metadata and required checklist fields in the sample record, and replace the example accessions with
the actual component sample accessions before submitting.
