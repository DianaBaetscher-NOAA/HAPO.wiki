Working on Sedna for now...

    (base) [dbaetscher@sedna databases]$ srun -c 1 -t 01:00:00 --pty /bin/bash
    (base) [dbaetscher@node02 ~]$ module load bio/blast

move over FASTA file from Diana's laptop to Sedna:

    (base) AKCJM140-DB23:blastdb diana.baetscher$ scp Phocoena_CR_sequences_Dryad_040418.fasta dbaetscher@161.55.52.157:/home/dbaetscher/workdir/blast/databases
dbaetscher@161.55.52.157's password: 
Phocoena_CR_sequences_Dryad_040418.fasta                                  100%   36KB 226.8KB/s   00:00   

the format for makeblastdb is the following:

    (base) [dbaetscher@node02 databases]$ makeblastdb -in Phocoena_CR_sequences_Dryad_040418.fasta -parse_seqids -title "hapo_CR" -dbtype nucl


    Building a new DB, current time: 04/17/2026 11:52:06
    New DB name:   /home/dbaetscher/workdir/blast/databases/Phocoena_CR_sequences_Dryad_040418.fasta
    New DB title:  hapo_CR
    Sequence type: Nucleotide
    Deleted existing Nucleotide BLAST database named /home/dbaetscher/workdir/blast/databases/Phocoena_CR_sequences_Dryad_040418.fasta
    Keep MBits: T
    Maximum file size: 3000000000B
    Adding sequences from FASTA; added 58 sequences in 0.151575 seconds.