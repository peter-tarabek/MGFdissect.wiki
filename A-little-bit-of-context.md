# MGFdissect - how should it be used?  
MGFdissect is by no means a standalone software tool. It can only be used in combination with other programs. The minimum requirements are a program for generating/exporting of the original individual (sample) chromatogram MGF files (e.g. from a data dependent MS acquisition like AutoMS) and a program for reading and evaluation of MGF files (e.g., the NIST's [MS Search](https://chemdata.nist.gov/dokuwiki/doku.php?id=chemdata:nistlibs&redirect=1)). It makes sense to use MGFdissect when the analyst has to process and analyze a batch of similar samples with a plenty of substances occurring in at least 2 of all the samples in the batch. In that case, MGFdissect can find and group together the features with equal (within a tolerance window) parent ion m/z values and retention times.   
  
# Instructions  
1. Export your MS chromatograms from within e.g. the MS vendor's qualitative data processing software to .mgf file format.
2. Open R (RGui/RStudio) and run the script `mgf-diss.R` (any branch)
3. Follow the prompts:
    - Choose the database file (from branch_B upwards)
    - Select the individual mgf files from your directory system with a multiple file select (using either Shift + 'left mouse button' or Ctrl + 'left mouse button')
    - Choose the tolerance windows for m/z in ppm and RT in seconds. A value is accepted in the group if the difference between 2 consecutive values is max 1/2 of the tolerance window. For example, if the retention time tolerance window is 40 s and a certain feature has RT 350 s in sample_1 and RT 371 s in sample_2, this feature from sample_2 would be excluded from the feature group (and would have its own group or be added to a different group with matching m/z and RT values - based on the tolerance window rules again).
4. Wait until the script finishes - the resulting merged file is automatically saved in the same directory as the original individual .mgfs
5. Import the resulting merged mgf into the library search program  
  
# Using CSV compound database  
In the repo for branches B and C there is an example .csv database included (`mzmine_custom_db_POS.csv` and `mzmine_custom_db_NEG.csv`). The data on retention times need to be updated by the user before it can be used for automated mgf item annotation by MGFdissect (branches B and C). 
  
# Using SQLite compound database  
Combining results from various identification platforms or approaches into one consistent dataset can be a major bottleneck in streamlining the process of compound identification. Even though, still requiring quite a bit of manual data insertion, the use of a SQLite database can be a huge time and headache saver. By the use of SQL rules, queries and scripts one can achieve more complex tasks regarding data treatment in less time. Following factors come into play when considering combination and curation of identification results:
- some but not all compounds ionize in both positive and negative modes
- different platforms/programs and their associated databases use different names for the same substance, even matching through CAS numbers does not always work    
- suggested match lists from automated library identification workflows should always be reviewed by an experienced analyst because even the best sets of processing method parameters will deliver false positives
- identification results from samples always have to be compared against the blank   
    
In the repo for branches D and E there is a sample SQLite database included (`nts_db.db`). Within this database there are 3 tables: base, ions and res1.
- table "base" contains data on various compounds including names, most abundant ion types, RT (method dependent, data need to be updated by the user), masses, CAS numbers, various types of identifiers and even structures and usage data etc.
- table "ions" is a restructured "base" table in such a way so that it can be used for automated annotation of mgf items by compound name and in-blank non-/presence tags
- table "res1" can be used for the actual result combining by e.g. marking the presence in a sample or blank by 1 and non-presence by 0 (or _NULL_ if it is a sample)  
  
The repo contains also 2 sqlite example scripts. `CREATE res1_for_results_processing.sql` is intended for the creation of a new res1 table from an up-to-date base table and the script `update_blank.sql` can be used as a tool to transfer the data on non-/presence of compounds in blanks from the res1 table to ions table for later use within MGFdissect (branch_E).  
  
# Finalizing identification results  
Since the branches C, D and E actually reduce the number of mgf items for a specific feature (select only the most intense one) the presence of this specific feature should be checked against other samples and blank(s) through applying extracted ion chromatogram (EIC) filtering for the parent ion (using e.g. MS vendor software). The non-/presence of compounds in the various samples and blank(s) can then be again marked in the res1 table. 

