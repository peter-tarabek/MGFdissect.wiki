# Why use MGFdissect?

![logo](https://github.com/peter-tarabek/MGFdissect/assets/147313930/d60854e3-9049-4071-91d1-581b20ceee3d)

Identification of unknown compounds in various mixtures, such as environmental samples using mass spectrometry together with MS/MS libraries can be tedious and time consuming. One of the reasons is searching the libraries for the same features over and over as related samples often contain the same components. The MGF file format is a structurally simple text format with MS(/MS) chromatographic data and can be easily exported from MS vendor software and imported into programs for MS identification such as the [MS Search](https://www.nist.gov/programs-projects/tandem-mass-spectral-library). MGFdissect groups together the same features from multiple sample files based on m/z of the parent ions and retention time values and so it provides the user an option to skip repeated feature identification via library search.  

