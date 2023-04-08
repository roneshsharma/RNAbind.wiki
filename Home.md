### **Welcome to the RNAbind overview page**


### **OVERVIEW**
RNA-binding proteins (RBPs) bind to the mRNA or non-coding RNAs forming an RNA-protein complex, which play important roles in cellular processes. Computational prediction of RBPs help in annotating the protein function. In this study, we propose RNAbind to predict the RNA-binding proteins. To build RNAbind, first, we extract evolutionary-based features, physicochemical-based features, and structural-based features from the RNA-binding protein. Then, we use Support Vector Machine (SVM) and Random Forest (RF) classifiers to predict the extracted features. Performance is reported on the state-of-the-art benchmark dataset. Computational prediction of RBPs helps in annotating protein functions and understanding of RNA-binding domains.

### **DATASETS**

Train and Independent sets
-	[Data](https://github.com/roneshsharma/RNAbind) The sequences are provided in fasta format.

Source code
-	[Source code](https://1drv.ms/u/s!AgYzkr19G8BKtvc3egpxVHCf4vzivw?e=3tdHgO)

Usage:
To install RBPbind on Windows/Ubuntu system
    Unpack: unzip RBPbind.zip

Input 
    - Protein sequence

    - PSSM profile for the given sequence to be extracted by user using psiblast with nr database

    - HMM profile for the given sequence to be extracted by user using hhblits with uniprot20_2016_02 database

    - Spider2.hsa2, spider2.hsb2' and 'spider2.spd3' files to be extracted by user using SPIDER2 package available at https://apisz.sparks-lab.org:8443/downloads/Resource/Protein/2_Protein_local_structure_prediction/old_versions/SPIDER2-hse_local.tgz

All the files above to be prepared and compiled as MATLAB struct file to run new query protein sequence in order to predict as RBP or non-RBP. Sample file  "Query_data.mat" is available for demonstration.

To use RBPbind, run 'run_RNAbind.m' file using MATLAB software.


### **CITATION**
Sharma R., Chandra N., Tsunoda T., and Sharma A., [RNAbind: Prediction of RNA-binding protein using evolutionary, syntactical and physicochemical attributes of the protein sequence](), TBA , 2022 .

