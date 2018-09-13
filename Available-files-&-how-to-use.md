Available code
=====
* MCOD cleaning: code for the raw MCOD files. Converts strings into columns and subsets data into county specific datasets. 
* VRBIS + MCOD merge and cleaning: code to merge the cleaned MCOD dataset with VRBIS. Then does some basic cleaning of the merged file.
  - also generates a dataset of resident deaths to be used in the alcohol & drug scripts. 
* VRBIS cleaning: Does basic cleaning of the VRBIS file and generates a dataset of resident deaths to be used in the alcohol & drug scripts. 
* Alcohol deaths: code to generate numbers for the metrics on the Alcohol tab of the spreadsheet.
* Drug deaths: code to generate numbers for the metrics on the Drugs tab of the spreadsheet

How to use the code
=====
If you have VRBIS before 2016 and multiple cause of death data, you need to run the **MCOD cleaning** script to clean the multiple cause data. Then run the **VRBIS + MCOD death data cleaning** script to merge the two. 

If you have VRBIS data from 2016 or later, multiple cause codes should be included and you need to run **VRBIS data cleaning** script to clean the data. 

For the drug metrics, there are four levels. There is not code for level four since it requires manual review of coroner, medical examiner and/or toxicology reports. 

Available files 
=====
In addition to the code files, there is a spreadsheet in which to record each metric. Download this spreadsheet and record metrics there
* The third tab on the spreadsheet is for rates. Fill in population estimates on that tab for the rates to populate. 