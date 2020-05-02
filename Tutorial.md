The following provides an example of how METATRYP v. 1 can be used to identify shared peptides among taxa using a database of marine microorganisms. The tutorial will use a pre-assembled database. More information about the organisms in the database can be found here: Tutorial Database.

The tutorial assumed that you have followed the [Installation Instructions](https://github.com/saitomics/metatryp/wiki/Installation-Instructions), and that you have constructed the tutorial database by following step [4.B.](https://github.com/saitomics/metatryp/wiki/Installation-Instructions#4-initialize-the-sqlite-database-follow-a-or-b) from the installation. The tutorial also assumes that the main directory `/metatryp-master` is your current working directory.

### 1. List taxa in the database:
```
./bin/list_taxons.sh
```
This will list all the taxa in your database alphabetically. Example output:
```
Aciduliprofundum_boonei_T469
Alcanivorax_sp_DG881
Algoriphagus_machipongonensis_PR1
Alphaproteobacteria_sp_SAR11_HIMB5
Alteromonas_australica_H17
Alteromonas_macleodii_Black_Sea_11
Alteromonas_macleodii_D7
Alteromonas_macleodii_DE
Alteromonas_macleodii_HOT1A3
Alteromonas_macleodii_MIT1002
...
```

### 2. Generate a redundancy table for two taxa:
```
./bin/generate_redundancy_tables.sh --taxon-ids Alteromonas_macleodii_D7 Alteromonas_macleodii_DE --output-dir example2taxaRedundancy
```

### 3. Generate a redundancy table for taxa using a file of taxa ids:
```
./bin/generate_redundancy_tables.sh --taxon-id-file exampleTaxa.txt --output-dir example2taxaRedundancy
```
This file should be one taxon name per line in a text file.

### 4. Query taxon sequences for the presence of a peptide:
```
./bin/query_by_sequence.sh --sequence VAAEAVLSMTK
```
Can also use "fuzzy searching" to allow for amino acid mismatches. Use flag `--max-distance 2`. Note: fuzzy searching can be quite slow.  
**Output:**
```
query,taxon,lev_distance,match
VAAEAVLSMTK,Prochlorococcus_marinus_MIT9312,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9201,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9202,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9211,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9215,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9301,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9302,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9311,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9314,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9321,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9322,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_MIT9401,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_NATL1A,0,VAAEAVLSMTK
VAAEAVLSMTK,Prochlorococcus_sp_SB,0,VAAEAVLSMTK
VAAEAVLSMTK,Synechococcus_sp_CC9605,0,VAAEAVLSMTK
VAAEAVLSMTK,Synechococcus_sp_WH8102,0,VAAEAVLSMTK
VAAEAVLSMTK,Synechococcus_sp_WH_8016,0,VAAEAVLSMTK
VAAEAVLSMTK,Synechococcus_sp_WH_8109,0,VAAEAVLSMTK
```

### 5. Make a clean database:
The METATRYP software searches the database named `proteomics.db.sqlite`. To start with a clean database, either move the tutorial database file `proteomics.db.sqlite` to another location, rename it, or delete it. Then initialize a new sqlite database by following step [4.A.](https://github.com/saitomics/metatryp/wiki/Installation-Instructions#4-initialize-the-sqlite-database-follow-a-or-b) in the installation instructions. 
