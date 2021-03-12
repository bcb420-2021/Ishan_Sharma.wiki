Project Pathway for this dataset: Extract Gene list -> Perform pathway enrichment analysis -> Visualize data -> Interpret results.

Data Expression type: Bulk RNASeq expression data.

#Start with Sample of interest. 
#Extract RNA and do target enrichment
#Amplify and other things
#Sequence the data through sequencing machine
#Get Raw counts from aligning the FASTq file that sequencer produced
# Normalise the data

<h2> Data Set </h2>
Choosing expression data type: Micro array expressions are old whereas single cell RNAseq is new but requires heavy computational power. It would be best to work with Bulk RNASEq expression data. The general procedure which I'll be following for the data set cleanup is described in the [[Data set]] section. I've also added the names of platforms to use in the [[Insights]] section, which seemed easier to work with according to the video lecture. 

Finding Expressions data: It took me over 24 hours to get the metadata package installed, I have now begun to navigate through it to find a dataset I want to work on. There were some minor errors (for example me not noticing that I forgot to load the metadata packagee through a library() call to invoke the getSQLite function) but most of the time was spent on waiting for downloads and clearing out space, all works well now. 

<h3> DataSet for the Semester </h3>
After going through several SQLite queries on the GEOmetadb package, I was able to produce a list of queries which were recent (last 10 years), of interesting topics, worked with human tissues and had good coverage. <s>I selected [https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE155700 GSE155700] Different RNA profiles in plasma derived small and large extracellular vesicles of Neurodegenerative diseases patients.</s> I looked through other datasets which would be easier to work with as this one might get too complicated in my analysis. 
I've changed my dataset to [https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE154583 GSE154583] Comprehensive analyses of B cell compartments across the human body reveal novel subsets and a gut resident memory phenotype

<h3> Initialising the dataset </h3>
The getGeosupp files on the documentation features has more attributes than those shown in the lecture. Those additional ones helped me to download the supplementary files and fetch them at the same time.
There was a separation field missing in my read.delim function which is why I was getting a file formatted such that there is only 1 column and 20973 rows. The name of the column is a string of sample names (separated by space). The rows are also strings where first term is the gene name followed by counts ( again separated by space). 
It took me a long time to notice that when I use ncol on the data frame I got 1 however when I used colnames I got the names of samples, which should be the column names. The name of that 1 column was a giant string of space separated name. To solve that, I went as far as to create a new data frame by using a strsplit function however I took the advise of the professor and used a sep="  " as an argument to the read table appropriately.
< Study Design>
After getting counts per million data by running, I looked at how the study was grouped. There are 4 biological replicates of the spleen tissue and 3 for the gut. There was no metadeta or description on how the samples were names so I read all of them to find characteristics which could be adequately grouped to form a meaningful sample to analyze in the course. I chose to work on the samples of Donor1 (i.e. samples P1-P8) to analyze the differences two cell types: naive and MBC. P1-P4 are of naive type where as P5-P8 are of MBC type. 

 

<h3> The Pipeline</h3>
Find dataset -> Use HTSeq for raw counts -> use EdgeR to normalize the data

The dataset I've chosen to work with in this course is: Comprehensive analyses of B cell compartments across the human body reveal novel subsets and a gut resident memory phenotype

It has 43 samples and well organized and good quality supplementary files to work with. The summary on GEO for this dataset is: A comprehensive analysis of B lineage cells in various tissues of multiple healthy organ donors reveals tissue-specific differences and lack of correspondence between blood and tissues. New, functionally distinct memory B cell subsets were discovered, including one subset specific to the gut that has unique surface markers and a unique gene expression signature.

<h3> Getting The supplementary file data </h3> 
The getGEOSuppFiles() method used an equal to assignment the lecture rather than the <- assignment as recommended in the function documentation. I was getting a null error before but changing the assignmentoperatot to arrow fixed the issue! The function also has arguments for downloading the files within your working directory which I found really helpful.