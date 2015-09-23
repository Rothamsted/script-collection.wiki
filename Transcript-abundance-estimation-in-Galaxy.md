A typical workflow for estimating transcript abundance from RNA-seq data requires mapping the paired-end reads to a cDNA reference using tools like BWA or Bowtie and then running abundance quantification tools like RSEM or eXpress.

BWA and Bowtie produce SAM output that is sorted by the first column, the read names.

    bwa mem reference.fa reads1.fq reads2.fq > hits.sam
    bowtie2 reference.fa reads1.fq reads2.fq > hits.sam


This can be converted to BAM, a binary version of SAM, to save space.

    samtools view -Sb hits.sam > hits.bam

Express requires sorted SAM/BAM as input and produces counts

    express reference.fa hits.bam

It is very important that the SAM/BAM files provided to eXpress are sorted by read name [[see here](http://bio.math.berkeley.edu/eXpress/manual.html#sam)]. If not sure whether a SAM/BAM file is sorted by read name, it can be sorted using one of these commands depending whether the input is SAM or BAM:

    sort -k 1 hits.sam > hits.sam.sorted
    samtools sort -n hits.bam hits.sorted

The default behavior of *samtools sort* is to sort a BAM file by chromosome coordinates (not read names). Which bizzarely produces much smaller output files, half the size of the original BAM file.

    samtools sort hits.bam hits.bam.coord_sorted

Using eXpress on **coordinate-sorted** SAM/BAM input files produces completely different (**wrong**) results!

Unfortunately running BWA (toolshed.g2.bx.psu.edu/repos/devteam/bwa/bwa_mem/0.3.1) or Bowtie2 (toolshed.g2.bx.psu.edu/repos/devteam/bowtie2/bowtie2/0.6) in Galaxy not only runs BWA/Bowtie2 but also automatically converts the SAM to BAM, and sorts the BAM file by chromosome coordinates with the default _samtools sort_ command. So why does Galaxy want to sort the BAM file by chromosome coordinates? Because this is the required input for most visualization tools like IGV and Tablet. Galaxy wants to be helpful here with automating several steps, however, the output is unfortunately not compatible with eXpress.

We have decided to remove the *samtools sort* steps in BWA and Bowtie2 of our Galaxy instance. I wondered what others think? Should Galaxy bwa/bowtie2 wrappers re-sort the SAM output based on chromosome coordinates, without telling the user?
