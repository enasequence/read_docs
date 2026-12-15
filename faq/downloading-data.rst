================
Downloading Data
================

These questions cover downloading public ENA data.

Aspera
------

How Do I Download Public ENA Files With Aspera?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Use an IBM Aspera client containing ``ascp``. The `ENA Aspera download guide <../retrieval/file-download.html#using-aspera>`__ provides client download links and command examples for Unix, Linux, macOS and Windows.

Which Connection Details And Authentication Are Used For Public Read Downloads?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The `ENA guide <../retrieval/file-download.html#using-aspera>`__ specifies ``era-fasp@fasp.sra.ebi.ac.uk``, port ``33001``, and a private-key authentication file for public read downloads. See the guide for authentication guidance and command examples.

For assembled and annotated sequence files, follow the `separate Aspera instructions <../retrieval/file-download.html#downloading-assembled-and-annotated-sequence-data>`__.

Where Can I Find Information About Authentication Keys For Public Downloads?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For guidance on the authentication keys supplied with IBM Aspera Connect for public downloads,
see `IBM's transfer-client authentication-key documentation <https://www.ibm.com/docs/en/aspera-on-cloud?topic=ak-fasp-security-aspera-connect-transfer-client-authorized-keys-aspshell>`__.
Once your client is set up, follow the `ENA Aspera download instructions
<../retrieval/file-download.html#using-aspera>`__.

What Logs Should I Provide If I Have An Aspera Download Problem?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Add ``-L-`` to your ``ascp`` command to print logs to the terminal, and include the logs with your helpdesk ticket, as described in the `ENA Aspera guide <../retrieval/file-download.html#using-aspera>`__.

Globus
------

How Do I Download Public ENA Files With Globus?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The `ENA Globus download guide <../retrieval/file-download.html#using-globus>`__ links to the **EMBL-EBI Public Data** collection and identifies ``/vol1`` as the subfolder for ENA read and analysis data. Follow the collection link in that guide.

How Do I Find The Globus Path From An ENA FTP Link?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Remove the FTP scheme and hostname, keeping ``/vol1/`` and the remaining path. For example:

.. code-block:: text

   FTP:    ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR164/ERR164407/ERR164407.fastq.gz
   Globus: /vol1/fastq/ERR164/ERR164407/ERR164407.fastq.gz

See the path-conversion example in the `ENA Globus guide <../retrieval/file-download.html#using-globus>`__.

Checking Downloads
------------------

How Can I Check That My Download Is Complete?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Where a ``.md5`` file is available, calculate the downloaded file's MD5 value and compare it with the published value. See the checksum note in the `ENA download guide <../retrieval/file-download.html#downloading-files>`__.
