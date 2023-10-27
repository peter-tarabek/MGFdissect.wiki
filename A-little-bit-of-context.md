# MGFdissect - when should it be used?  
MGFdissect is by no means a standalone software tool. It can only be used in combination with other programs. The minimum requirements are a program for generating/exporting of the original individual (sample) chromatogram MGF files (e.g. from a data dependent MS acquisition like AutoMS) and a program for reading and evaluation of MGF files (e.g., the NIST's [MS Search](https://chemdata.nist.gov/dokuwiki/doku.php?id=chemdata:nistlibs&redirect=1)). It makes sense to use MGFdissect when the analyst has to process and analyze a batch of similar samples with a plenty of substances occurring in at least 2 of all the samples in the batch. In that case, MGFdissect can find and group together the features with equal (within a tolerance window) parent ion m/z values and retention times.   
  
# Workflow  
1. Export your MS chromatograms from within e.g. the MS vendor's qualitative data processing software to .mgf file format.
2. Open R (RGui/RStudio) and run the script `mgf-diss.R` (any branch)
3. Follow the instructions:
    - Choose the database file (optional from branch_B upwards)
    - Select the individual mgf files from your directory system with a multiple file select (using either Shift + 'left mouse button' or Ctrl + 'left mouse button')
    - Choose the tolerance windows for m/z in ppm and RT in seconds. A value is accepted in the group if the difference between 2 consecutive values is max 1/2 of the tolerance window. For example, if the retention time tolerance window is 40 s and a certain feature has RT 350 s in sample_1 and RT 371 s in sample_2, this feature from sample_2 would be excluded from the feature group (and would have it's own group or be added to a different group with matching m/z and RT values - based on the tolerance window rules again).
4. Wait until the script finishes - the resulting merged file is automatically saved in the same directory as the original individual .mgfs
5. Import the resulting merged mgf into the library search program  

