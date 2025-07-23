## Input files for METHOD

------

## Compulsory files

 The user will find [[ here | 1-how-to-use-METHOD#running-a-test-with-the-provided-examples ]] how to get **examples of the compulsory files**, these are downloadable from Zenodo.


### The measurements or intensities file (anndata format): 

The measurements are the intensities of the ions across the spots of the tissue.
For each dataset, the intensities file must follow an 'Annotated Data' format as stated by the AnnData python library, it is saved with the extension is `.h5ad`.

We provide in the examples the .h5ad files of two datasets, these files were obtained
from METASPACE programmatically, using their tool `metaspace-converter`.

### The annotations files (.csv format)

  <details>
  <summary>
  Description and example
  </summary>
   
   The <b>annotations files</b> are tab delimited .csv file provided by the user,
   which has to contain the columns specified by METASPACE (LINK)

   Our method uses specifically the following columns:
   - <code>mz</code> the float corresponding to each annotated $m/z$ or ion
   - <code>formula</code> is the string of the chemical formula assigned to each ion
   - <code>msm</code> float, the Match Score Metric, which gauges the confidence of individual spectral matches based on spatial distribution and peak match confidence
   - <code>offSampleProb</code> the float expressing the probability of an ion of being outside of the tissue, between 0 and 1 
   - <code>fdr</code> the false discovery rate of the annotation (probability that the ion is erroneously attributed to the formula)
   - <code>moleculeIds</code> 
   - <code>moleculeNames</code> 
   
   The provided examples contain the tables exactly as downloaded from METASPACE.
   
   Our method currently supports 4 types of annotation: HMDB, LipidMaps, CoreMetabolome and KEGG
 
  </details>



### The reference tables: Pathways, and compound identifiers in KEGG nomenclature

We provide in the folder `metabolites-mappings` that contain both types of files in the adequate format.
For further information, see the sections below.
  <details>
  <summary>
  Pathways files in .mmt or .gmt format
  </summary>
  XXXXXXX

  </details>

<details>
  <summary>
  Tables of  compound identifiers
  </summary>
  XXXXXXX

  </details>


### The parameters file

A single .tsv file must be prepared, whether for running several datasets at once, or for running one single dataset.

We provide an example in `METHOD/datasets-parameters/example-data`

It consists of XX columns:
* sdfs
* sdf








