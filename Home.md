![logo](https://github.com/peter-tarabek/MGFdissect/assets/147313930/d60854e3-9049-4071-91d1-581b20ceee3d)
  
# Why use MGFdissect?  
  
Identification of unknown compounds in various mixtures, such as environmental samples using mass spectrometry together with MS/MS libraries can be tedious and time-consuming. One of the reasons is searching the libraries for the same features over and over as related samples often contain the same components. The MGF file format is a structurally simple text format with MS(/MS) chromatographic data and can be easily exported from MS vendor software and imported into programs for MS identification such as the [MS Search](https://www.nist.gov/programs-projects/tandem-mass-spectral-library). MGFdissect groups together the same features from multiple sample files based on m/z of the parent ions and retention time values and merges them into a single file output and so it provides the user an option to skip repeated feature identification via library search. The result is an immense overall speed up of the library search based identification process (up to 84 % time saving). The optional use of custom (in-house) databases with 'compound name'-'parent m/z'-'retention time' data can be beneficial as well. Last but not least, if a compound has been marked during some previous identification process (e.g., using vendor qualitative data processing software) as "already identified and not present in the blank" or "already identified but present in the blank", such cases can be optionally auto-tagged within the resulting merged mgf file.    

<div align="center">
    <img src="https://github.com/peter-tarabek/MGFdissect/assets/147313930/161bde4e-3770-4eb9-a945-4dc7802e3a36" alt="scheme" width="600"/>
</div>      
<br>

# What can be achieved with the various branches of MGFdissect?  
  
1. In the main branch (branch_A) the script does as the figure below shows: plain merging, grouping and ordering of records ('parent m/z'-'retention time')  
  
2. In branch_B the same happens, except this time it will also search a custom database (.csv file type) of 'compound name'-'parent m/z'-'retention time' data and put the compound name at the beginning of the line when suitable match is found (based on m/z and retention time window criteria)   
    
3. In branch_C (on top of what is done in branch_B) the number of items in each group is always reduced to only 1 representative, the most intense one (based on the sum of MS line intensities). This is useful when in the post-processing the extracted ion chromatogram (EIC) sample peaks are always checked against the blank.  
  
4. In branch_D the same happens as in branch_C but compounds are searched in a SQLite .db instead of a .csv file type database. This is the preferred way since the merging of other results can be achieved within the sqlite environment as well (see the *context* [section on SQLite](https://github.com/peter-tarabek/MGFdissect/wiki/A-little-bit-of-context#using-sqlite-compound-database))  
  
5. Branch_E does the same as branch_D but also puts a tag at the beginning of the record line based on non-/presence in blanks (see the *context* [section on SQLite](https://github.com/peter-tarabek/MGFdissect/wiki/A-little-bit-of-context#using-sqlite-compound-database)) 
  
<div align="center">
    <img src="https://github.com/peter-tarabek/MGFdissect/assets/147313930/4151f163-9a16-4d71-9442-1999f0834040" alt="mgf-merge" width="800"/>  
</div> 
<br> 
  
Proceed to [A little bit of context](https://github.com/peter-tarabek/MGFdissect/wiki/A-little-bit-of-context)
  

