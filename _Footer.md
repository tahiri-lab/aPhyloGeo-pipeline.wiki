**1. Clone this repo.**

    git clone https://github.com/tahiri-lab/aPhyloGeo-pipeline.git
    cd aPhyloGeo-pipeline


**2. 🚀 Install dependencies.** <br><br>
***2.1 If you do not have Conda installed, then use the following method to install it. If you already have Conda installed, then refer directly to the next step (2.2).***

    # download Miniconda3 installer
    wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
    
    # install Conda (respond by 'yes')
    bash miniconda.sh
    
    # update Conda
    conda update -y conda
    
  
 ***2.2 Create a conda environment named aPhyloGeo and install all the dependencies in that environment.***<br>
 
 
    # create a new environment with dependencies 
    conda env create -n aPhyloGeo -f environment.yaml
    
    
 ***2.3 Activate the environment***   <br>
 
    conda activate aPhyloGeo
    
**3. Configure the workflow**

-   **Prepare the config file**:

	Modify the values of parameters and threshold in the [`config.yaml`](https://github.com/tahiri-lab/aPhyloGeo-pipeline/blob/main/config/config.yaml) according to the research needs.  <br>
	
	**Note**:  Please modify the corresponding values and do **NOT** change the parameter names or file names.

-   **Prepare the input files**:
	- A file of multiple sequences alignment in FASTA format
	- A CSV file includes environmental data on the geographical habitat of the studied species

**4. Execute the workflow.**

**Run workflow**

    
    # In a conda environment where all dependencies are already installed
    # Specify the maximum number of CPU cores to be used at the same time.
    # To use N cores: --cores N or -cN.
    
    snakemake --cores all