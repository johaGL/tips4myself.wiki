## How to use METHOD in the command line


The execution of METHOD takes XX minutes on the provided example data. 
The execution time depends on the number of spots and the number of ions per dataset.


The following instructions assume that you have already all the requirements to run the method.
Below we explain how to proceed.


Please prepare your files as explained the section [[ 2 Input files|2-input-files ]]. 


Once your input files are ready, you must organize them in the following folder structure:

```
MySMProject
├── METHOD    <- cloned version of our method in your workspace
├── data
│   ├── dataset1_data
│   │   ├── 
│   │   └──  
│   ├──  metabolites-mappings  <-  the files of reference 
├── figures        <- empty folder for graphics results   

└── parameters   <- location of the .tsv file(s) for execution parameterization
```

The folder `parameters` must contain the tab delimited (.tsv) files that provide the parameters for
running the analysis on each dataset. One .tsv file may contain one to several datasets. 
For more information visit the section 'Input files'
Also `parameters` must be the working directory.



The cloned METHOD folder must be at the same location as data/, figures/ and parameters/.
The method generates .log files that will be automatically saved in your working directory.


Locate yourself in the cloned METHOD folder, 

The basic command is:
```
python3 -m METHOD $INPUT_FILE $DATA_FOLDER $FIGURES_FOLDER
```
----------
Command compulsory parameters:

- `INPUT_FILE`:  the relative or absolute path to the .tsv parameters file 
- `DATA_FOLDER`  : where the datasets' folders are stored (e.g. `data`)
- `FIGURES_FOLDER` : where the graphical results (plots) will be saved
---------


We recommend to run a test with the provided examples if this is the
first time you use METHOD.  See the section below.


### Running METHOD with the provided examples

To perform a test using the examples we provide, please **download**
and uncompress our examples from [Zenodo](https://zenodo.org/records/10826303). The structure of the downloaded folder is:

```
examples-sm-data
├── LP-example0      <-  first dataset
│   ├── LP-example0.h5ad
│   ├── LP-example0-HMDB.csv
│   └── LP-example0-LipidMaps.csv
├── LP-cerebellum-rat    <- second dataset 
│   ├── LP-cerebellum-rat.h5ad
│   ├── LP-cerebellum-rat-HMDB.csv
│   ├── LP-cerebellum-rat-LipidMaps.csv
└── metabolites-mappings        <- reference files
    ├── WIKIPATHWAYS_human_multi_id_redundant.mmt
    ├── KEGG_hsa_pathways_compounds_R110.gmt
    ├── CoreMetabolome-to-KEGG_05-07-24.tsv
    ├── LipidMaps-to-KEGG_10-18-24.tsv
    └── HMDB-to-KEGG_05-07-24.tsv

```

Make sure to put that `examples-sm-data` folder at the same level as
 `figures` and `METHOD`:
```commandline
myworkingdir
├── METHOD
├── examples-sm-data  ->  the downloaded directory explained above
├── figures
...
```


locate yourself in 




## The output

The output files are saved in the folders that you specified as $DATA_FOLDER and $FIGURES_FOLDER




 

