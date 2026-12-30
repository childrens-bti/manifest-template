# Proteomics Manifest Readme

| Column Name | Required | Explanation | Allowed Values | Data Type | Example Entry | BTI Derived |
| ---- | ---- | ---- | ---- | ---- | ---- |  ---- |
| participant_id | True | Unique identifier for the participant from whom the sample was collected | | string | P_5P2QIUH2 | True |
| event_id | True | Unique identifier for the clinical event associated with the participant; formerly sample_id | | string | S_0000012 | True |
| aliquot_id | True | Unique identifier for a specific aliquot | | string | AL_0000025_T_Prot | True |
| external_participant_id | False | External, user-provided (non-unique) identifier for participants from whom the sample was collected | | string | PID1899 | |
| cohort_participant_id | False | Participant identifier as used within a specific cohort/study; interchangeable with external_participant_id when the two differ | | string | COH-PT1899 | |
| external_event_id | False | External, user-provided (non-unique) identifier for events linked to the same participant; formerly external_sample_id | | string | 7316-11566 | |
| external_aliquot_id | False | External, user-provided identifier linked to a specific aliquot (if leveraged for multiple assays, comprised of aliquot_id + T/N + assay performed) | | string | 1549608_T_Prot | |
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
| proteomics_experiment | True | The type of proteomics data generated. Must match experimental_strategy: Whole Cell Proteomics = Proteome, Phospho-Proteomics = Phosphoproteome, Ubiquitylomics = Ubiquitylome, Acetylomics = Acetylome, Glycoproteomics = Glycoproteome | "Proteome", "Phosphoproteome", "Ubiquitylome", "Acetylome", "Glycoproteome" | string | Phosphoproteome |  |
| file_name | True | Name of the file. For Bruker timsTOF runs, submit the `.d` folder as one archive: "ZIP" for `.d.zip`, or "TAR" for `.d.tar`, `.d.tar.gz` or `.d.tgz` | | string | NCI-11Plex-13-F12A-z11358.mzML | |
| file_format | True | Format of the file | "FASTQ", "BAM", "BAI", "CRAM", "CRAI", "GVCF", "VCF", "TBI", "MAF", "PDF", "HTML", "DCM", "IDAT", "SVS", "GPR", "CNS", "TXT", "PNG", "CSV", "PED", "SEG", "TAR", "TSV", "MZML", "RAW", "ZIP" | string | MZML | |
| file_size | True | Reported file size in bytes | | integer | 235000 | |
| file_hash_type | True | Hash algorithm used to generate file hash | "MD5", "SHA1", "SHA256", "SHA512", "ETag" | string | MD5 | |
| file_hash_value | True | Full hash value of the file | | string | 938c2cc0dcc05f2b68c4287040cfcf71 | |
| sequencing_center | False | Name of the center generating sequencing data | | string | Harvard Med School | |
| instrument_platform | True | Name of the platform used to obtain data | | string | Orbitrap Fusion Lumos | |
| experimental_strategy | True | Name of the type of experiment being performed | "Whole Cell Proteomics", "Phospho-Proteomics", "Ubiquitylomics", "Acetylomics", "Glycoproteomics" | string | Phospho-Proteomics |  |
| acquisition_type | True | Data acquisition type | "DDA", "DIA" | string | DDA |  |
| ion_fragmentation | True | Peptide fragmentation method used for MS/MS | "HCD fragmentation", "CID fragmentation" | string | HCD fragmentation |  |
| enrichment_approach | True | Enrichment method used; must match experimental_strategy: "whole proteome" for Whole Cell Proteomics, "phosphopeptide enrichment" for Phospho-Proteomics, "ubiquitin remnant (K-GG) enrichment" for Ubiquitylomics, "acetyl-lysine enrichment" for Acetylomics, "glycopeptide enrichment" for Glycoproteomics | "whole proteome", "phosphopeptide enrichment", "ubiquitin remnant (K-GG) enrichment", "acetyl-lysine enrichment", "glycopeptide enrichment" | string | phosphopeptide enrichment |  |
| quantification_technique | True | Approach used for peptide quantification | "LFQ", "TMT", "SILAC" | string | TMT |  |
| quantification_labeling_method | True | Method used for labeling or NA if label-free |  | string | TMT11plex |  |
| quantification_label_id | True | Specific label used or NA if label-free | | string | 127N | |
| chromatography_approach | True | Column type used for liquid chromatography | | string | C18 | |
| fractionation_approach | True | Method used to fractionate sample, or None if the sample was not fractionated | "HpH", "None" | string | HpH |  |
| fraction_number | False | Number of fractions generated for sample. Required when fractionation_approach is HpH; leave blank if not fractionated |  | integer | 12 |  |
| FFPE | True | Is the sample preserved in FFPE | "True", "False" | boolean | False | |
| PI_name | True | Principal Investigator of the project | | string | Fonseca | True |
| project_id | True | Permanent project ID from the Core's Baserow: PI code and number, or `HIDDEN` for samples that should not be used | | string | BR-001 | True |
| organism | True | Binomial name of organism with full genus name | "Homo sapiens", "Mus musculus" | string | Homo sapiens | |
| host_organism | False | Host organism binomial name when the sequenced sample is a xenograft. Required when composition is "Patient Derived Xenograft" or "Xenograft" | "Mus musculus" | string | Mus musculus |  |
| reported_gender | False | Reported gender of the participant. Required when organism is "Homo sapiens" | "Female", "Male", "Not Reported" | string | Female | |
