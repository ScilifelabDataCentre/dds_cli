.. _download-guide:

Downloading your data from DDS
##############################

Your data is in our Data Delivery System (DDS). This guide downloads it **one folder at a time**.
If a download stops (lost connection, full disk), you only repeat that one folder instead of
starting over.

Before you start:

* Install the DDS tool and log in: :doc:`instructions <installation_epigenica>`.
* Replace ``<DDS_PROJECT_ID>`` (e.g. ``epigenica00022``) and ``<project_name>`` below with the
  values in your report and email.
* Make sure you have enough free disk space. The ``bam`` and ``demultiplexed`` folders are the
  largest.

What is in your project
=======================

You do not need to download everything. Use this table to choose the folders you need. Each row
matches one download line in step 2.

.. list-table::
   :header-rows: 1
   :widths: 25 40 25 10

   * - Folder
     - What it contains
     - Download it if you want to
     - Size
   * - ``README.md``, ``docs/``
     - Project description and background
     - read about the project and methods
     - small
   * - ``reports/``
     - The analysis report (``reports/qmd/report_server.html``) with embedded reproducible code.
       The analyses use `EpigenicR <https://github.com/Epigenica/EpigenicR>`_, our R package, and
       the code also shows how to use it.
     - **read the results** (start here)
     - small
   * - ``codes/``
     - Settings used to run the analysis, e.g. ``barcodes.tsv`` (sample barcodes used for
       demultiplexing) and ``minute.yaml`` (reference genome, fragment size, UMI length, barcode
       mismatches)
     - reproduce or check how the data was processed
     - small
   * - ``data/``
     - Reference and annotation files used in the analysis
     - reproduce the analysis
     - small to medium
   * - ``results/results_qc/``
     - Analysis files and the EpiPeak (EPK) object ``epk_object.rds``: signal matrices, QC
       statistics and enrichment results in one R object
     - continue the analysis in R
     - medium
   * - ``results/Enrichment/``
     - Enrichment results per feature set (e.g. protein-coding genes)
     - use the enrichment results outside the report
     - medium
   * - ``results/minute_output/reports/``
     - MultiQC, FastQC and mapping-statistics reports; ``stats_summary.txt`` has mapping rates,
       library sizes and duplication levels per sample
     - check data quality in detail
     - small
   * - ``results/minute_output/stats/``, ``log/``
     - Statistics and log files from every step of the
       `MINUTE pipeline <https://minute.readthedocs.io/en/latest/>`_
     - troubleshoot or audit the processing
     - small
   * - ``results/minute_output/groups.tsv``, ``libraries.tsv``
     - Sample groups and libraries as given to the pipeline
     - match samples to files
     - small
   * - ``results/minute_output/bigwig/``
     - Signal tracks per sample (``.bw``), ready to load in a genome browser such as IGV
     - **view the signal along the genome**
     - medium to large
   * - ``results/minute_output/bam/``
     - Read alignments (``.bam``, with ``.bai`` index)
     - run your own analysis on aligned reads (e.g. peak calling)
     - large
   * - ``results/minute_output/demultiplexed/``
     - Raw reads per marker and sample (``.fastq.gz``)
     - re-process the data from scratch, or deposit it in a public archive
     - large

Most users need ``reports/`` and ``results/minute_output/bigwig/``. For downloading ``bam/`` and
``demultiplexed/`` you will need to have enough space available on your local system or server.

1. See what is in your project
==============================

.. code-block:: bash

   dds ls -p <DDS_PROJECT_ID>

2. Download, one folder per line
================================

Run the lines one by one. Each line downloads one folder into its own local folder (``-d``).

.. code-block:: bash

   # Report, documentation and analysis code
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/README.md --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/reports   --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/docs      --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/codes     --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/data      --verify-checksum -d /path/to/local_folder/

   # Results
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/results_qc --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/Enrichment --verify-checksum -d /path/to/local_folder/

   # Pipeline output (largest folders last)
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/reports       --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/stats         --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/log           --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/groups.tsv    --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/libraries.tsv --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/bigwig        --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/bam           --verify-checksum -d /path/to/local_folder/
   dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/demultiplexed --verify-checksum -d /path/to/local_folder/

``--verify-checksum`` checks that every file arrived complete and unchanged.

3. If a download fails
======================

1. Delete the local folder of **that line only**, e.g.
   ``rm -rf /path/to/local_folder``, for example:
   
   if the following download command fails:

   .. code-block:: bash
    
      dds data get -p <DDS_PROJECT_ID> -s <project_name>/results/minute_output/bigwig --verify-checksum -d /path/to/bigwig/
   
   then delete the folder:
   
   .. code-block:: bash
   
      rm -rf /path/to/bigwig/
      
   The folder given with ``-d`` must not exist before a download starts.
2. Free up disk space if that was the problem.
3. Run the same line again.

Folders that downloaded successfully do not need to be downloaded again.

Need help?
==========

Contact us at |contact_email| and include the line that failed and the error message.
