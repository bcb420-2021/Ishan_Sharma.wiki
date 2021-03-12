Project Pathway for this dataset: Extract Gene list -> Perform pathway enrichment analysis -> Visualize data -> Interpret results.

Data Expression type: Bulk RNASeq expression data.

#Start with Sample of interest. 
#Extract RNA and do target enrichment
#Amplify and other things
#Sequence the data through sequencing machine
#Get Raw counts from aligning the FASTq file that sequencer produced
# Normalise the data

<h3> The Pipeline</h3>
Find dataset -> Use HTSeq for raw counts -> use EdgeR to normalize the data

The dataset I've chosen to work with in this course is: Comprehensive analyses of B cell compartments across the human body reveal novel subsets and a gut resident memory phenotype

It has 43 samples and well organized and good quality supplementary files to work with. The summary on GEO for this dataset is: A comprehensive analysis of B lineage cells in various tissues of multiple healthy organ donors reveals tissue-specific differences and lack of correspondence between blood and tissues. New, functionally distinct memory B cell subsets were discovered, including one subset specific to the gut that has unique surface markers and a unique gene expression signature.

<h3> Getting The supplementary file data </h3> 
The getGEOSuppFiles() method used an equal to assignment the lecture rather than the <- assignment as recommended in the function documentation. I was getting a null error before but changing the assignmentoperatot to arrow fixed the issue! The function also has arguments for downloading the files within your working directory which I found really helpful.