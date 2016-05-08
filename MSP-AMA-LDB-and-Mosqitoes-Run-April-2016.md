This is what we hope will be the final run for the mosquito paper. MSP1 and AMA have been amplified by PCR from LDB and mosquitoes with MIDs and run on miseq 2x300.
Step1:
##MOVING FILES around from Kure to different places.
1. To Christian's Computer
SujatasMacbookPro:~ sujata$ ssh balasubr@kure.unc.edu
[balasubr@kure-login1 ~]$ cd /proj/julianog/HTSF/160415_UNC21_0307_000000000-ANLD5
[balasubr@kure-login1 160415_UNC21_0307_000000000-ANLD5]$ ls
AMA_1_ATCAC_L001_R1_001.fastq.gz  AMA_4_ACAGT_L001_R2_001.fastq.gz
AMA_1_ATCAC_L001_R2_001.fastq.gz  MSP_1_GCCAA_L001_R1_001.fastq.gz
AMA_2_CGATG_L001_R1_001.fastq.gz  MSP_1_GCCAA_L001_R2_001.fastq.gz
AMA_2_CGATG_L001_R2_001.fastq.gz  MSP_2_CAGAT_L001_R1_001.fastq.gz
AMA_3_TGACC_L001_R1_001.fastq.gz  MSP_2_CAGAT_L001_R2_001.fastq.gz
AMA_3_TGACC_L001_R2_001.fastq.gz  MSP_3_CTTGT_L001_R1_001.fastq.gz
AMA_4_ACAGT_L001_R1_001.fastq.gz  MSP_3_CTTGT_L001_R2_001.fastq.gz
[balasubr@kure-login1 160415_UNC21_0307_000000000-ANLD5]$ sftp sujata@152.2.170.151
Connecting to 152.2.170.151...
Warning: Permanently added '152.2.170.151' (RSA) to the list of known hosts.
sujata@152.2.170.151's password: 
sftp> ls  
SBTutorial         examples.desktop   sequence_reads     
sftp> ls
SBTutorial         examples.desktop   sequence_reads     
sftp> cd sequence_reads
sftp> ls
MSPAMA19Apr2016         eijkman_seq_backups     
sftp> cd MSPAMA19Apr2016
sftp> ls
sftp> put *        
(this puts everything from the folder you are sitting in, into the folder you got into through ftp)
sftp> bye

To linjtlab
[balasubr@kure-login1 160415_UNC21_0307_000000000-ANLD5]$ cp * /proj/linjtlab/sequence_reads/HTSF/MSPAMA19April2016/.
(in the background, make folders in linjtlab and 152.2 for these runs)

##THINGS BEFORE STARTING SEEKDEEP EXTRACTOR
First put pfama1.id file into the seekdeep data folder using sftp
unzip any gz files by using gunzip command

##EXTRACTOR
sujata@juliano:~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPAMA19April2016DataExtraction$ 

    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/AMA_1_ATCAC_L001_R1_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/AMA_1_ATCAC_L001_R2_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50


Low reads on some MIDs, Christian says can concatanate the R1 and R2 to get more data. So Copied files into 
new folder under MSPAMA19April2016Data called ConcatanatedFiles

    $ cat AMA_2_CGATG_L001_R1_001.fastq AMA_2_CGATG_L001_R2 >AMA2_001.fastq

You have to be in the extraction directory so it can put the extracted files in there. The .id files need to be in here (unless you are providing their location in the command). The location of the data file needs to be provided for the -fastq flag
SO THE FINAL EXTRACTION COMMAND FOR THE AMA1 INDICES IS

    sujata@juliano:~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPAMA19April2016DataExtraction$
Seek Deep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/AMA1_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/AMA2_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/AMA3_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/AMA4_001.fastq -id pfama1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50

FOR THE MSP1 INDICES

    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/MSP1_001.fastq -id pvmsp1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/MSP2_001.fastq -id pvmsp1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50
    SeekDeep extractor -fastq /home/sujata/sequence_reads/MSPAMA19Apr2016/MSPAMA19APril2016Data/ConcatanatedFiles/MSP3_001.fastq -id pvmsp1.id -multiplex -checkComplement -qualWindow 50,5,18 -minLen 100 -maxLen 400 -qualWindowTrim -variableStart 50

Check Extraction Stats and Extraction Profile by more command
Do this extraction for each fastq file in the Data directory

##QLUSTER
First upload the the qluster txt files AMAApr2016Qluster.txt into dir AMAApril2016 and MSPApr2016Qluster.txt into dir MSPApril2016 to the directory above extraction directory. 
Second put the illumina_lkmer2 file into the extraction directory alongside the extractor files with the .id file
SECOND MAKE DIRECTORIES TO PUT QLUSTER FILES 
Run this command int he directory above the Extraction directory. 
Make directories AMAApril2016 and MSPApril2016 "Files for process clusters"

    sujata@juliano:~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/AMAApril2016$
SeekDeep makeSampleDirectories -file AMAApr2016Qluster.txt -dout filesForProcessClusters_TODAY
    sujata@juliano:~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPApril2016$
SeekDeep makeSampleDirectories -file MSPApr2016Qluster.txt -dout filesForProcessClusters_TODAY


Then run qluster command (WHERE TO BE WHEN RUNNING THIS COMMAND - Inside each extraction directory)
For AMA1 Indices and Output
SeekDeep qluster -fastq example.fastq -par path/to/SeekDeepCode/SeekDeepParametersFiles/illumina_lkmer2 -noHomopolymerWeighting
SeekDeep makeSampleDirectories -file MSP1.txt -dout filesForProcessClusters_TODAY
Steph's command is
sequenceTools batch -run qluster -endingfastq -fastqTHIS -markChimeras -par/home/param_files_illumina_lkmer1 -noHomopolymerWeighting -additionalOut ../finalclustering/locationByIndex/1.tab.txt -alninfodr
Run on Screens 
Hybrid Final Command for AMA1

    SeekDeep batch -run qluster -ending fastq -fastq THIS -markChimeras -par ~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPAMA19April2016DataExtraction/illumina_lkmer2 -noHomopolymerWeighting -alnInfoDir alnCache -additionalOut ~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/AMAApril2016/filesForProcessClusters_2016-04-25_09.37/locationByIndex/1.tab.txt 

Change tab numbers for each index

Hybrid Final Command for MSP1

    SeekDeep batch -run qluster -ending fastq -fastq THIS -markChimeras -par ~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPAMA19April2016DataExtraction/illumina_lkmer2 -noHomopolymerWeighting -alnInfoDir alnCache -additionalOut ~/sequence_reads/MSPAMA19Apr2016/MSPAMAApril2016SeekDeepWork/MSPApril2016/filesForProcessClusters_2016-04-20_09.06/locationByIndex/1.tab.txt 

Change tab numbers for each index

4.28.2016
Jessica wants to get all the LDB files together, then run clustering and then use that PopUID file to run the mosquitoes. 
Charlotte ran some samples of AMA and Jessica wants to include that. 
Also include 1737 for MSP1

5.8.2016
There are multiple calls on one PopUID. Some are shorter than 100bp. Christian had his length parameters set at 50-400 I will therefore reextract and start over.


