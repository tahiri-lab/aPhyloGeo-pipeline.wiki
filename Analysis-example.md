<p align="justify">In 2001, Uphyrkina et al. conducted a study on the geographical partitioning of modern leopards (Panthera pardus) using DNA sequence variation in two mtDNA regions: 1) a 611 bp segment of the nicotinamide adenine dinucleotide hydrogen 5 (NADH-5) gene, and 2) a 116 bp segment of the control region (CR). However, the study did not include an integrated analysis of molecular genetic variation and specific environmental features, which is a crucial aspect in understanding the complex relationships between genetic variation and environmental factors.

# Datasets preparation

<p align="justify">In this example, we employed the aPhyloGeo-pipeline and sampled 31 NADH-5 gene segment sequences from the leopard subspecies mentioned in the article of Uphyrkina et al. (2001). For each leopard subspecies sample, the corresponding geographical information was provided in the article. The average temperatures of the relevant areas from 1984 to 2000 were extracted by referencing the NASA/POWER and Daily Gridded weather datasets (Marzouk, 2021). By integrating genetic and environmental data with the aPhyloGeo-pipeline, our study provides new insights into the geographical partitioning of leopards and contributes to a better understanding of the genetic mechanisms underlying their adaptation to different environments.

## Genetic dataset

<p align="justify">The 31 NADH-5 gene sequences from leopards were aligned using the MUSCLE software (Edgar, 2004) to generate a multiple sequence alignment. The alignment programs vary based on data type, amount, and study purpose. For this reason, the aPhyloGeo-pipeline does not include alignment, offering more flexibility in choosing alignment strategies for a wider range of research projects. After completing alignment, the results (in FASTA format) are used as input for aPhyloGeo-pipeline.
<p align="justify">Samples information and sequencing methods were described in the literature (Uphyrkina et al., 2001), including GenBank accession numbers (AY035260-AY035275, AY035277-AY035290, AY035292).

## Environmental dataset

The monthly temperature data for regions corresponding to each leopard sample was collected from the [NASA/POWER website](https://power.larc.nasa.gov/data-access-viewer/) based on the geographical information provided in the article.

<p align="justify">The study focused on nine geographical areas, namely Amur, Central Africa, India, Java, North Chinese, Persian, South Arabian, South Chinese, and Sri Lanka. Based on the hypothesis that subspecies variation in leopards is related to seasonal temperature variations, the temperature data was categorized into four seasons, and the seasonal averages were calculated from 1984 to 2000.

# Workflow deployment

Conda is an open-source package and environment management system that simplifies the installation of multiple software packages and their dependencies. The aPhyloGeo-pipeline relies on Conda for efficient and accurate dependency installation. 

All dependencies required by the aPhylo-Geo-pipeline are recorded in our [YAML file](https://github.com/tahiri-lab/aPhyloGeo-pipeline/blob/main/environment.yaml), which is used by Conda to install the necessary packages and minimize the risk of errors during installation. This approach provides a streamlined solution for installing and managing the dependencies of aPhyloGeo-pipeline, making it an accessible tool for researchers in various fields.

# Workflow configuration

To configure the aPhyloGeo-pipeline, the YAML file must be completed with the required parameters. 

The simplest way to do this is by modifying the [template YAML file](https://github.com/tahiri-lab/aPhyloGeo-pipeline/blob/main/config/config.yaml) provided by aPhyloGeo-pipeline according to the specific research needs while ensuring the parameter and file names remain unchanged. 

The parameters that need to be set include:

# Workflow running


# Output
