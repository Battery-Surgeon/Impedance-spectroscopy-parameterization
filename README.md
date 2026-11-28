Export_to_XLSX is a script that can take all the data files in a folder, extracting the frequency, real impedance, and imaginary impedance and calculate all the impedance spectroscopy parameters (IS) and tau 
values for each sample.  There is a peak finder as well to find maxima in the values for M'', Z'', and Tan delta based on number and a stastic of nearest neighbor values to reduce or eliminate outlying data points.
Default values for sample thickness and electrode area are included, but individual values can be used with some modification, this will loop through all the files and create one XLSX for each data file.

This code was written with AI assistance to simply extracting electrochemical data without time consuming work with factory software from different instruments, or expensive software bundles.   The spreadsheet format
should simplify data management if not using python, and also reduces any calculations dowstream for large data sets as this is pre-calculated for plotting later.

Originally this was written to extract from Solartron 1260 legacy instrumentation, but has shown adaptable to other hardware such as Parstat and NOVO.

Once data is exported to XLSX, other scripts were weritten to manage the data in different ways for the various types of plots for full parameterization.d

For scripts 2-9, they were designed to manually go through the steps in order.  That is, data accumulated in script 2 will be used in later scripts.  Data in script 3 will be used later, and so on.  By the time you get into script 4-9, these will pull on the data stored in excel spreadsheets in earlier steps.

Perhaps this has the potention to become a singular package, instead of compartmentalized and specializesd (and perhaps buggy) script.

