A typical workflow for estimating transcript abundance from RNA-seq data requires mapping the reads to a transcript reference using tools like BWA or Bowtie and then running EM-based quantification tools like RSEM, Salmon or eXpress. One of the fundamental assumptions of such EM-based inference methods is that observations (i.e. reads or alignments) are made “at random”. This means, for example, that alignments should not be sorted by target or position [see [here](http://bio.math.berkeley.edu/eXpress/manual.html#sam) or [here] (http://sailfish.readthedocs.org/en/latest/salmon.html#using-salmon)]. Using coordinate sorted alignments would produce completely wrong transcript abundances.

BWA and Bowtie produce unsorted, random SAM output. In the case of paired-end data, the pairs occur together, but are still in a random order with respect to the target transcripts.

    bwa mem reference.fa reads1.fq reads2.fq > hits.sam
    bowtie2 reference.fa reads1.fq reads2.fq > hits.sam


Express requires random SAM/BAM as input and produces counts

    express reference.fa hits.bam


Running BWA (toolshed.g2.bx.psu.edu/repos/devteam/bwa/bwa_mem/0.3.1) or Bowtie2 (toolshed.g2.bx.psu.edu/repos/devteam/bowtie2/bowtie2/0.6) in Galaxy not only runs BWA/Bowtie2 but also automatically converts the SAM to BAM, and sorts the BAM file by chromosome coordinates with the default _samtools sort_ command. 

    samtools view -Sb hits.sam > hits.bam
    samtools sort hits.bam hits.sorted

So why does Galaxy want to sort the BAM file by chromosome coordinates? Because this is the required input for most visualization tools like IGV and Tablet. Galaxy wants to be helpful here with automating several steps, however, the output is unfortunately not compatible with eXpress, Salmon and RSEM.

This means for the time being the sorted BAM files **must** be reshuffled again in order to be used in EM-based methods. The easiest way of doing this in Galaxy is to use the *samtools_sort* tool with the parameter (-n read name). This basically converts the coordinate-sorted BAM back to a "randomly-ordered" BAM file.

    samtools -n sort hits.sorted.bam hits

This is a very ineffective and slow way of doing things. Galaxy developers have promised to provide a fix for it by allowing to choose between sorted or random output types when running the BWA/Bowtie mapping.

