
# Installation
### Download bacLIFE and install dependencies

Clone the bacLIFE repository using git and navigate to the folder:

```
 git clone https://github.com/Carrion-lab/bacLIFE.git bacLIFE
 cd bacLIFE/
```
bacLIFE uses conda environments to integrate the various tools required. To install the necessary environments, run the following commands:

```
mamba env create -f ENVS/bacLIFE_download.yml
mamba env create -f ENVS/bacLIFE_environment.yml
mamba env create -f ENVS/bacLIFE_environment_BAKTA.yml
mamba env create -f ENVS/antismash.yml
mamba env create -f ENVS/bigscape.yml
```
> Although it is possible to use `conda` instead of `mamba`, we recommend using mamba for package installation due to its faster performance in installing all the required packages.

# Download genomes and reduce redundancy (optional)
### Download the accession names
Activate the conda environment to access the tools for connecting with the NCBI database and downloading genomes:

```
conda activate bacLIFE_download
cd download/
```

Obtain a list of accession IDs by downloading a table from [NCBI Genome Datasets](https://www.ncbi.nlm.nih.gov/datasets/genome). 

***
_**We highly recommend filtering atypical genomes and incomplete/contaminated metagenome assembled genomes (MAGs). These will often result in (extreme) outliers or cause problems downstream.**_ NCBI already offers a basic filter. Alternatively, tools such as CheckM(2) or BUSCO can be used to asses genome completeness and contamination as in the original bacLIFE publication.
***


![ncbi_datasets](https://github.com/user-attachments/assets/9c3ca75f-cc0a-4694-882f-22187585ebc5)

To convert the downloaded table to the required format (a single-column file with Assembly Accession), use this command in the `download/` folder:


```
tail -n +2 ncbi_dataset.tsv | cut -f2 > NCBI_accs.txt
```

> You can merge multiple searches by combining different ncbi_dataset.tsv files.

> You want a list of NCBI accesions (e.g. GCF_000007805.1) Generally this is the second column in the downloaded table. If it is the first column use: tail -n +2 ncbi_dataset.tsv | cut **-f1** > NCBI_accs.txt

### Download and uncompress the FASTA files

The following command will download all the genomes present in the file `NCBI_accs.txt` created in the previous step.

```
mkdir genomes/
cd genomes/
bit-dl-ncbi-assemblies -w ../NCBI_accs.txt -f fasta -j 10
gzip -d ./*.gz
```

### Download metadata and remove redundancy at >99% Average Nucleotide Identity (ANI)
This step downloads metadata for each genome to enable accurate name annotation. Next, the genomes are clustered based on 99% Average Nucleotide Identity (ANI) to eliminate redundancy among nearly identical genomes.

```
cd ../
python main_script_download.py
```

You can change the default ANI threshold to 99.9% (to let trough more genomes). Recommended when working on a (sub)species level.

```
python main_script_download.py --threshold 0.001
```
For more advanced dereplication or dereplication of MAGs I would recommend checking [dRep](https://github.com/MrOlm/drep) or [skANI](https://github.com/bluenote-1577/skani)

### Making sure everything is ready
Before starting bacLIFE, you should have the following in your directory (`bacLIFE/download/`):
-   "genomes_renamed/": Directory where the non-redundant genomes with the filenames ready for bacLIFE are stored.
-   "METADATA_MERGED.txt": File with the following columns: 'scientific_name', 'NCBIid', 'cluster_membership', 'representative' and 'bacLIFE_name'
- **Check if all genomes have been renamed in the correct format. NCBI submissions and metadata can sometimes vary in character usage, which occasionally might result in wrongly formatted names.** e.g. Sometimes genomes are uploaded as "uncultured_Genus" which then becomes uncultured_Genus_XXX_O.fna, this needs manual correction before proceeding as the correct naming woould be "Genus_sp_XXX_O.fna".



# Executing bacLIFE clustering module
> Remember to deactivate the conda environment `bacLIFE_download` if you want to jump to the next section (**"Executing bacLIFE"**) right after this one!
### Activate bacLIFE clustering module conda environment and download dependencies. 

```
conda activate antismash_bacLIFE
download-antismash-databases
conda deactivate 

conda activate bacLIFE_environment
python src/download_dependencies.py
```
> Databases are downloaded in advance to enable offline use.

### Prepare input files
The input must be FASTA assemblies stored in the `data/` directory, all with name that should follow the format "*Genus_species_strain_O.fna*". You have some example genomes in correct name format in the `data/` directory. Remember to remove them so they are not incorporated in your analysis
```
rm data/* 
```

If genomes were downloaded as described in the previous section **'Download genomes and reduce redundancy'**, the folder directory `download/genomes_renamed/` already contains the genome files in the correct name format and they only have to be moved to the `data/` folder .
```
mv download/genomes_renamed/* data/
```
 

Once you have your genomes in the format "*Genus_species_strain_O.fna*"* and stored in the `data/`, you  must use the script *src/rename_genomes.R* to change the input genome strain names into a bacLIFE friendly format in the following way:
```
Rscript src/rename_genomes.R data/ names_equivalence.txt
```
This script changes the name of the input genome files by replacing the strain name into a barcode to avoid bacLIFE crashes \
I.e Pseudomonas_fluorescens_FDAARGOS-1088_O.fna --> Pseudomonas_fluorescens_X0001_O.fna \
The file "names_equivalence.txt" contains the correspondent name matching and needs to be present in the main directory before running bacLIFE.

> *In the genome format name, the user must avoid adding any special characters, that is not a alphabet letter, number , dash or dot. This applies specially to the strain name which also should be of less than 10 characters long.

> After running the renaming script is good to do a quick check of the genome names and the names_equivalence file. Sometimes, weird characters or names can results in a genome missing from the equivalence file or having an incomplete name. 


### Executing Snakemake

The configuration file 'config.json' allow users to change some important parameters that are used during the workflow
```
{
    "threads" : 32,
    "mcl_inflation_value": 3.0,
    "linclust_identity": 0.95,
    "threads_bakta": 1,
    "threads_antismash": 1,
    "MIBiG_version": 4.0,
    "GCF_cutoff": 0.7,
    "phylo_database" : "amphora2",
    "phylo_diversity": "low"
}

```
-  'threads': total number of cpus or threads to use. 
-  'mcl_inflation_value': The inflation value utilized in the Markov clustering process determines the level of granularity in the resulting clusters. A default value of 3.0 is employed.
-  'linclust_identity': The default sequence similarity threshold applied for clustering prior to the Markov clustering is set at 0.95, which corresponds to a 95% sequence similarity level.
- 'threads_bakta/antismash': number of cpus or threads to use for prokka/antismash
- 'MIBiG_version': See [Big-SCAPE wiki](https://github.com/medema-group/BiG-SCAPE/wiki/04.-MIBiG-&-References) , or select "Skip" to not use any MIBiG database.
- 'GCF_cutoff': See [Big-SCAPE wiki](https://github.com/medema-group/BiG-SCAPE/wiki/04.-MIBiG-&-References)
- 'phylo_database': Specifies the marker database to be used in PhyloPhlan3, with the default setting being "amphora2".

bacLIFE is written using the Snakemake workflow manager and it can be executed using the following command from the main directory. 

```
snakemake -j 24 --use-conda
```

> `-j` specifies the number of maximum CPU cores to use for the whole process. If this flag is ommitted, Snakemake will use all the available CPU cores in the machine. Make sure this number is never lower then "threads" in the "config.json".

### bacLIFE outputs
Two primary output are generated in the main folder. 
-   `MEGAMATRIX_renamed.txt` is a matrix where each row represents a gene cluster, and each column represents the presence of these clusters in different genomes, along with their annotations from different databases. 
-   `big_scape_binary_table_renamed.txt` is a matrix where each row represents a Gene Cluster Family (GCF) or a cluster of Biosynthetic Gene Clusters (BGCs), and each column represents the presence of these clusters in different genomes. 

Intermediate outputs are stored in the intermediate_files/ directory. Within this folder, we can find different files such as:
-   `annot/` subdirectory contains the prokka outputs for each genome. These outputs include annotation files such as `.gbk`, `.faa`, `.gff`, and `.ffn`, among others.
-   `antismash/` folder contains the antiSMASH results for each genome.
-   `BiG-SCAPE/bigscape_output/` folder contains the output files of BiG-SCAPE. bacLIFE uses as default the clustering at 0.70 BiG-SCAPE distance to generate the absence/presence table `big_scape_binary_table_renamed.txt`
-   `combined_proteins/` contains a fasta file `combined_proteins.fasta` with all the proteins of all bacteria used as input.
-   `clustering/` contains the intermediate files of the clustering of proteins such as diamond blastp, MMseq2 and Markov clustering results. File `protein_cluster` is a fasta file which contains the aminoacid sequences of the representative protein of each protein cluster generated. This files is used as input for functional annotations to get insights of the function of each gene cluster.  
-   `pfam_out`, `dbcan_annotation`, `eggnog_annotation`, `cog_annotation` and `kegg_annotation` folders include the results of functional annotations of the representative protein sequence of each gene cluster generated in the clustering.

### Generate metadata

To be able to run the Lifestyle prediction module and the Shiny app (next modules of the bacLIFE pipeline) you have to modify the `mapping_file.txt` file. This file is generated at the end of the clustering module in the main folder. It consists of a two column tab-separated file where the first column specifies the genome name (as established in the `data/` directory) and the second column specifies the Lifestyle of that genome. Every genome lifestyle is annotated as 'Unknown' when the file is generated. User have to manually annotate the genomes with their information of interest. Genomes with no lifestyle information must be annotated as "Unknown". Note that additional columns can be added to the file with other metadata information.


# Lifestyle prediction module
The user can test the predictability of their metadata with the machine learning model random forest using the script `src/classifier.R` and specifying the location of `mapping_file.txt` and `MEGAMATRIX_renamed.txt` in addition to the column name of the metadata variable that the user wants to predict

```
Rscript classifier_src/classifier.R mapping_file.txt MEGAMATRIX_renamed.txt Lifestyle
```
ROC plots showing the model evaluation for the different classes present in the metadata column shosen are generated and stored in `classifier/`

If good accuracy is accomplished, the user can use the model for predictions of genomes labeled as 'Unknown' in the mapping file. The resulting augmented metadata is stored in the new file `mapping_file_augmented.txt`
  
# bacLIFE App (Analytical module)
In order to initiate the shiny app, the following snakemake output files need to be droped in the 'Shiny_app/input/' directory.


-   `MEGAMATRIX_renamed.txt`
-   `mapping_file.txt` or `mapping_file_augmented.txt` (if `mapping_file_augmented.txt` is used, name should be changed to `mapping_file.txt` in the 'Shiny_app/input/' so it can be readed in the app)
-   `intermediate_files/BiG-SCAPE/big_scape_binary_table_renamed.txt`
-   `intermediate_files/BiG-SCAPE/annotation.txt`
-   `intermediate_files/combined_proteins/combined_proteins.fasta`
-   `names_equivalence.txt`

To be able to see the antismash user interface of each input genome within the bacLIFE Shiny app, the folder `intermediate_files/antismash/` needs to be placed in the `Shiny_app/` folder. 

Users have the option to either manually relocate these files or utilize the following script from the main bacLIFE directory to automatically transfer all the required files to the 'Shiny_app/input/' directory.

```
python src/prepare_app_inputs.py
```

After having prepared these input files, users should move the working directory to `Shiny_app/` and open the script `app.R` in Rstudio and click in the upper right '**run app**' button to initiate the bacLIFE app and enjoy visualizing all their results!
Note that user may move the `Shiny_app/` folder and all its content to a local computer and lunch Rstudio locally.
All packages needed for the app are automatically installed when running the app if they are not installed. /
An example of the app can be found in `app_example.zip`

The bacLIFE app is a comprehensive tool designed to analyze the distribution of genes and biosynthetic gene clusters across genomes. It is composed of five sections, each with specific functions and features aimed at providing users with a visual representation of the vast amounts of data generated by the analysis. Let’s look at each section of the app:

### Exploration
This first section enables the user to perform Principal Coordinate Analysis (PCoA) based on dice dissimilarity and dendrogram visualization of the gene level and Biosynthetic Gene (BGC) level absence/presence matrices, both levels being divided into different tabs in the app. Users can annotate the plots with the different columns present in the metadata file: mapping_file.txt. The gene level matrix can also be aggregated by a database ID such as COG, KEGG, DBCAN, and PROKKA. BGCs can also be visualized in a heatmap.

### Clustering
The clustering section offers different methods for clustering (knn, hdbscan, cut dendrogram) in order to generate new bacterial groups and metadata. Clustering can be performed on the two principal components (visualized in the previous section) of the chosen matrix by knn or hdbscan, and cutting the dendrogram created with the chosen matrix”. Once the clustering is done, the user can visualize the distribution of the predicted lifestyles in each cluster made in the tab 'Lifestyle Preservation'

### Pan-core analysis
Pancore analysis, provides an overview of the pancore-gene clusters or pancore-BGC clusters defined by the original metadata or the new bacterial groups new metadata generated in clustering. The COG hierarchy functional annotation of the gene clusters present in each genome is shown in the "Pan-Genome" tab. Users can group genomes by metadata categories to view the variance in functionality and number of genes. The "Core-Genome" section presents the functions of the core-gene clusters of the complete dataset as well as the core-gene clusters of metadata groups and their overlap. The number of unique genes per sample can also be extracted from the subsection “Unique Genes”, and a brief overview of the COG categories and their description can be observed in the last subsection: “About”

### Statistics
This section generates different plots to visualize the gene level and BGC level statistics between the previously established bacterial groups, generated in the Clustering section. The statistics can be done at the gene level (MCL, COG, KEGG, DBCAN, PROKKA) and at the BGC level (per Gene Cluster Family - GCF). Fisher test in combination with basic relative presence statistics are used to study the distribution of the gene clusters among the metadata.” Since these are paired tests, two groups must be selected by the user for the comparison. Once selected, the button “Go” can be pressed and the user can move onto the “Statistics” subsection, where the plots will be shown. The user also has the option to look for specific queries in the new mapping file (shown in the main page of this section) and even download those selected queries or the full table.

### Download fasta
Users can download the sequences in fasta format of a gene cluster or database id of interest of the complete dataset or specific bacteria