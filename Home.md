Welcome to the VarCap wiki!

## 1. Preperation of project

Go to the varcap directory and call the 00_setup_project.sh with the absolute path to the raw read file directory
and the desired absolute path to the output directory (If not existent, it will be created.) Alternatively you can also
add the reference as a third option, however the reference can also be added later.

Command: 
bash 00_setup_project.sh /path/to/fastqfolder /path/to/my/outputdir_01 [/path/to/reference.fasta]

## 2. Quality control and reference processing

Command: 
bash AAA_quality_check_raw.sh
or with reference:
bash AAA_quality_check_raw.sh [/path/to/reference.fasta]

## 3. Setup index for mapping and preocede with mapping

Command:
bash 002_A_mapping.sh

## 4. Variant calling

The mapped reads are used for variant calling, except for cortex, which uses the decomposed (unmapped) reads.

Command:
bash 003_A_variant_calling.sh

## 5. Collecting and filtering variants

Command:
bash 004_A_generate_vcfs.sh

Output files in vcfs folder:

Vcfs:
* Fully filtered file: *filter_2tags.vcf
* Filtered only by frequency: *filter_2.vcf
* Raw file: *cov.vcf

Pdfs:
* Coverage plot: *coverages.pdf
* Frequency plot: *frequency.pdf

For detailed information see the [VARCAP README]( https://github.com/ma2o/VarCap/blob/master/README_varcap_3.0.txt)