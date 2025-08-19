### Remove primer sequences

    # Activate the cutadapt environment:
    (base) AKCJM140-DB23:HAPO_test diana.baetscher$ conda activate cutadaptenv
    (cutadaptenv) AKCJM140-DB23:HAPO_test diana.baetscher$

Primer sequences for cutadapt:

    Ppho_Con1F-smRNA | CGACAGGTTCAGAGTTCTACAGTCCGACGATCTACTCCTTGAAAAAGCCCATTGTA
    Ppho_Con7R-rd2 | GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCTATGGTCCTGAAGTAAGAACCAGATG

    # and the sequences without the Illumina primers
    Ppho_Con1F - TACTCCTTGAAAAAGCCCATTGTA
    Ppho_Con7R - ATGGTCCTGAAGTAAGAACCAGATG


    # Test on one file:
    (cutadaptenv) AKCJM140-DB23:rawdata diana.baetscher$ cutadapt -g TACTCCTTGAAAAAGCCCATTGTA -G ATGGTCCTGAAGTAAGAACCAGATG -o ../trimmed/AukeBayTest1_S193_R1_trimmed.fastq.gz -p ../trimmed/AukeBayTest1_S193_R2_trimmed.fastq.gz AukeBayTest1_S193_L001_R1_001.fastq.gz AukeBayTest1_S193_L001_R2_001.fastq.gz
    This is cutadapt 4.6 with Python 3.10.13
    Command line parameters: -g TACTCCTTGAAAAAGCCCATTGTA -G ATGGTCCTGAAGTAAGAACCAGATG -o ../trimmed/AukeBayTest1_S193_R1_trimmed.fastq.gz -p ../trimmed/AukeBayTest1_S193_R2_trimmed.fastq.gz AukeBayTest1_S193_L001_R1_001.fastq.gz AukeBayTest1_S193_L001_R2_001.fastq.gz
    Processing paired-end reads on 1 core ...
    Done           00:00:00         1,105 reads @  20.5 µs/read;   2.93 M reads/minute
    Finished in 0.026 s (23.374 µs/read; 2.57 M reads/minute).

    === Summary ===

    Total read pairs processed:              1,105
    Read 1 with adapter:                   1,102 (99.7%)
    Read 2 with adapter:                   1,103 (99.8%)
    Pairs written (passing filters):         1,105 (100.0%)

    Total basepairs processed:       167,635 bp
    Read 1:        83,966 bp
    Read 2:        83,669 bp
    Total written (filtered):        113,712 bp (67.8%)
    Read 1:        57,527 bp
    Read 2:        56,185 bp

    === First read: Adapter 1 ===

    Sequence: TACTCCTTGAAAAAGCCCATTGTA; Type: regular 5'; Length: 24; Trimmed: 1102 times

    Minimum overlap: 3
    No. of allowed errors:
    1-9 bp: 0; 10-19 bp: 1; 20-24 bp: 2

    Overview of removed sequences
    length	count	expect	max.err	error counts
    21	  1	0.0	2	0 1
    23	6	0.0	2	0 5 1
    24	1095	0.0	2	937 142 16


    === Second read: Adapter 2 ===

    Sequence: ATGGTCCTGAAGTAAGAACCAGATG; Type: regular 5'; Length: 25; Trimmed: 1103 times

    Minimum overlap: 3
    No. of allowed errors:
    1-9 bp: 0; 10-19 bp: 1; 20-25 bp: 2

    Overview of removed sequences
    length	count	expect	max.err	error counts
     3	4	17.3	0	4
    24	7	0.0	2	0 7
    25	1088	0.0	2	1065 18 5
    26	4	0.0	2	0 4


Looks great. Let's run it on the rest of the files.

     # set DATA= to the directory with the rawdata files
     DATA=/Users/diana.baetscher/Desktop/HAPO_test/rawdata

     # below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
     NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
     echo "${NAMELIST}"

    # this provides the "basename" for the files, each of which has a read 1 and read 2

    # Iterate over all elements in the above array
    for i in ${NAMELIST}; do
      cutadapt --discard-untrimmed -g TACTCCTTGAAAAAGCCCATTGTA -G ATGGTCCTGAAGTAAGAACCAGATG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
    done


### Dada2 processing for ASVs

    # unzip files 
    (cutadaptenv) AKCJM140-DB23:trimmed diana.baetscher$ pigz -d *.gz