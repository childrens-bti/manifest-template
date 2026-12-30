# Single Cell Spatial Manifest Readme

| Column Name | Required | Explanation | Allowed Values | Data Type | Example Entry | BTI Derived |
| ---- | ---- | ---- | ---- | ---- | ---- |  ---- |
| participant_id | True | Unique identifier for the participant from whom the sample was collected | | string | P_5P2QIUH2 | True |
| event_id | True | Unique identifier for the clinical event associated with the participant; formerly sample_id | | string | S_0000012 | True |
| aliquot_id | True | Unique identifier for a specific aliquot | | string | AL_0000025_T_scRNA | True |
| external_participant_id | False | External, user-provided (non-unique) identifier for participants from whom the sample was collected | | string | PID1899 | |
| cohort_participant_id | False | Participant identifier as used within a specific cohort/study; interchangeable with external_participant_id when the two differ | | string | COH-PT1899 | |
| external_event_id | False | External, user-provided (non-unique) identifier for events linked to the same participant; formerly external_sample_id | | string | 7316-11566 | |
| external_aliquot_id | False | External, user-provided identifier linked to a specific aliquot (if leveraged for multiple assays, comprised of aliquot_id + T/N + assay performed) | | string | 1549608_T_WGS | |
| organism | True | Binomial name of organism with full genus name | "Homo sapiens", "Mus musculus" | string | Homo sapiens | |
| host_organism | False | Host organism binomial name when the sequenced sample is a xenograft. Required when compisition is "Patient Derived Xenograft" or "Xenograft" | "Mus musculus" | string | Mus musculus | True |
| reported_gender | False | Reported gender of the participant. Required when organism is "Homo sapiens" | "Female", "Male", "Not Reported" | string | Female | |
| spatial_unit | True | Physical capture element that one barcode represents, defined by the assay technology. | | string | spot | |
| sample_type | True | Text term that represents a description of the kind of tissue collected with respect to disease status | "Tumor", "Normal", "Virus-infected", "Unknown", "Not Reported" | string | Normal | |
| tumor_descriptor | True | Descriptor of tumor status or clinical tumor context for the sample; must be NA for normal samples | "Deceased", "Initial CNS Tumor", "Metastatic", "Post-treatment", "Primary Tumor", "Progressive", "Progressive Disease Post-Mortem", "Recurrence", "Relapse", "Residual", "Second Malignancy", "Unknown", "NA" | string | NA | |
| composition | True | Tissue type the collected sample comes from | "Bone Marrow", "Buffy Coat", "Derived Cell Line", "Not Available", "Not Reported", "Patient Derived Xenograft", "Xenograft", "Patient Derived Organoid", "Peripheral Blood Mononuclear Cells", "Peripheral Whole Blood", "Saliva", "Solid Tissue", "Umbilical Cord Blood", "Patient-Derived T Cells", "Modified T Cells", "Patient-Derived Primary Cells", "iPSC-Derived Organoid", "Cerebrospinal Fluid", "Embryonic Stem Cell Derived Cell Line" |  string | Bone Marrow | |
| bio_replicate | False | Label identifying the biological replicate this sample represents | | string | Rep1 | |
| dose_1 | False | Dose for treatment_1 in a simultaneous combination treatment | | string | 10 nM | |
| dose_2 | False | Dose for treatment_2 in a simultaneous combination treatment | | string | 20 nM | |
| treatment_1 | False | First component of a simultaneous combination treatment administered or applied to the sample | | string | temozolomide | |
| treatment_2 | False | Second component of a simultaneous combination treatment administered or applied to the sample | | string | radiation | |
| cell_line_composition | False | Culture media used for the cell line, for a "Derived Cell Line" composition | | string | DMEM/F12 | |
| cell_line_passage | False | Numeric passage number for the cell line, for a "Derived Cell Line" composition | | integer | 12 | |
| timepoint | False | Timepoint associated with the treatment, collection, or experiment | | string | 24h | |
| parental_model_id | False | Identifier for the parental model. Required for model-derived samples, including cell lines, xenografts, organoids, and other derived cell-line models; use this value for participant_id for model submissions | | string | CNMC-XD760 | |
| model_id | False | Identifier for the submitted model, including genetically modified cell lines or other model derivatives. Required for model-derived samples, including cell lines, xenografts, organoids, and other derived cell-line models | | string | CNMC-XD760-mCherry-Luciferase | |
| local_dir_path | False | SMB directory path on the L Drive for the source data. Required when file_source_platform is local_drive or bti_aws_and_local_drive | | string | smb://cnmc.org/cri/Lab/CancerImmunology-BTI | |
| aws_s3_path | False | S3 URI for the submitted data location. Required when file_source_platform is bti_aws or bti_aws_and_local_drive | | string | s3://bucket/prefix | |
| file_source_platform | True | Source platform where files are stored and from which they are harmonized | "bti_aws", "local_drive", "bti_aws_and_local_drive", "cgc", "kids_first", "sra", "synapse" | string | bti_aws | |
| sequencing_batch | False | Sequencing batch identifier | | string | 30-XXXXXXXX | |
| file_name | True | Name of the file | | string | NCI-11Plex-13-F12A-z11358.fastq | |
| file_format | True | Format of the file | "FASTQ", "BAM", "BAI", "CRAM", "CRAI", "GVCF", "VCF", "TBI", "MAF", "PDF", "HTML", "DCM", "IDAT", "SVS", "GPR", "CNS", "TXT", "PNG", "CSV", "PED", "SEG", "TAR", "TSV", "mzML", "TIF", "TIFF", "BTF", "BIGTIFF", "raw", "ZIP" | string | FASTQ | |
| file_size | True | Reported file size in bytes | | integer | 529600 | |
| file_hash_type | True | Hash algorithm used to generate file hash | "MD5", "SHA1", "SHA256", "SHA512", "ETag" | string | MD5 |
| file_hash_value | True | Full has value of the file | | string | 938c2cc0dcc05f2b68c4287040cfcf71 | |
| sequencing_center | False | Name of the center generating sequencing data | | string | Harvard Med School | |
| instrument_platform | True (FASTQ files) | Name of the platform used to obtain data | "Complete Genomics", "Illumina", "Ion Torrent", "LS454", "SOLiD", "ONT", "DNBSEQ", "Other" | string | Illumina | |
| instrument_model | False | Specific model of sequencing instrument used. | string | Model name of the instrument used for sequencing | NovaSeq 6000 | |
| experimental_strategy | True | The sequencing strategy used to generate the data file. | "scRNA-Seq", "snRNA-Seq", "Spatial Transcriptomics" | string | scRNA-Seq | |
| end_bias | True (FASTQ files) | The end of the cDNA molecule that is preferentially sequenced | "3'-end", "5'-end", "Full-length" | string | Full-length | |
| assay_type | True | Chemistry used to generate Visium expression signal (poly(A) capture vs targeted probe capture) | | string | Probe_Based_GEX | |
| library_type | True (FASTQ files) | Specify the library modality. | "GEX" | string | GEX | |
| library_selection | True (FASTQ files) | Library selection method. | "Affinity Enrichment", "Hybrid Selection", "miRNA Size Fractionation", "PCR", "Poly-T Enrichment", "Random","rRNA Depletion", "Other" | string | Poly-T Enrichment | |
| library_strand | True (FASTQ files) | Library strandedness. | "Stranded", "Unstranded", "First Stranded", "Second Stranded", "Not Applicable" | string | Stranded | |
| library_construction | True | The library construction method including version. | | string | 10X V3 | |
| feature_type | True (FASTQ files) | 10x Feature Barcode Technology for cellranger-multi (molecule for insitu output) | "gex", "vdj", "ab" | string | ab | |
| total_reads | False | Total number of reads that align to the reference. | | integer | 525600 | |
| UMI_barcode_read | True (FASTQ files) | The type of read that contains the UMI barcode. | "index1", "index2", "read1", "read2", "Not Applicable" | string | index1 | |
| UMI_barcode_offset | True (FASTQ files) | The offset in sequence of the UMI barcode. | | integer | 16 | |
| UMI_barcode_size | True (FASTQ files) | The length of the UMI barcode sequence. | | integer | 10 | |
| spatial_barcode_read | True (FASTQ files) | The type of read that contains the spatial barcode. | "index1", "index2", "read1", "read2", "Not Applicable" | string | read2 | |
| spatial_barcode_offset | True (FASTQ files) | The offset in sequence of the spatial barcode. | | integer | 16 | |
| spatial_barcode_size | True (FASTQ files) | The length of the spatial barcode sequence. | | integer | 10 | |
| cDNA_read | True (FASTQ files) | The type of read that contains the cDNA read. | "index1", "index2", "read1", "read2", "Not Applicable" | string | read1 | |
| cDNA_read_offset | True (FASTQ files) | The offset in sequence of the cDNA read. | | integer | 0 | |
| is_paired_end | False | If FASTQ files, are the reads paired end? Required when inputs are FASTQ files. | "True", "False", "NA" | boolean/string | True | |
| read_pair_number | False | Denotes whether a submitted FASTQ file contains forward (R1) or reverse (R2) reads for paired-end sequencing. Required when inputs are FASTQ files. | "R1", "R2", "NA" | string | R1 | |
| flow_cell_barcode | False | Flow cell barcode. Wrong or missing information may affect analysis results. Required when inputs are FASTQ files. | | string | H0164ALXX140820 | |
| lane_number | False | The basic machine unit for sequencing. For Illumina machines, this reflects the physical lane number. Wrong or missing information may affect analysis results. Required when inputs are FASTQ files. | | string | 1 | |
| is_adapter_trimmed | False | Were adapters trimmed from sequencing data? Required when inputs are FASTQ files. | "True", "False" | boolean | False | |
| adapter_sequencing | False | Base sequence of the sequencing adapter. Required when adapters were not trimmed. | | string | AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT | |
| probe_set | False | Targeted probe panel used for transcript capture in probe-based spatial assays (FFPE). Not used for polyA capture spatial assays. | | string | Human_Transcriptome_Probe_Set_v1.0 | |
| reference_genome | False | Reference genome version. Required when file_format is "BAM" or "CRAM" | | string | GRCH38 | |
| FFPE | True | Is the sample preserved in FFPE | "True", "False" | boolean | False | |
| image_type | True | Type of microscopy or derived image associated with the spatial dataset. | "brightfield", "fluroscence_dark", "fluroscence_colorized", "cytassist" | string | brighfield | |
| slide_id | True | Identifier of the physical spatial capture slide on which the tissue section was placed. | | string | V19J01-123 | |
| capture_area | True | Capture area identifier on a Visium slide. Use Not Applicable if the concept doesn’t apply. | "A1", "B1", "C1", "D1", "Not Applicable" | string | A1 | |
| section_thickness | False | Physical thickness of the tissue section mounted on the slide. (units: µm) | | float | 10 | |
| section_depth_order | False | Ordering of serial sections cut from the same block (1 = first/closest). Use to preserve depth relationships across sections. | | integer | 3 | |
| anatomical_region | False | Anatomical region the section represents. | | string | brain | |
| orientation | False | Orientation of the tissue section relative to anatomical axes of the organism. | | string | anterior-posterior | |
| PI_name | True | Principal Investigator of the project | | string | Fonseca | True |
| project_id | True | Permanent project ID from the Core's Baserow: PI code and number, or `HIDDEN` for samples that should not be used | | string | BR-001 | True |
