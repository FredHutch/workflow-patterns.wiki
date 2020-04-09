Description:

- Align single-ended FASTQ data against a BWA index tarball

Tool:

- Repository: [https://github.com/lh3/bwa](https://github.com/lh3/bwa)
- Container: [quay.io/fhcrc-microbiome/bwa](https://quay.io/repository/fhcrc-microbiome/bwa?tag=latest&tab=tags)

Authors:

- Tool Author: [Heng Li](https://scholar.google.com/citations?user=HQv0p0kAAAAJ&hl=en)
- Module Author: Samuel Minot, Ph.D.

Inputs:

- Tuple with sample name and FASTA file
- Tarball containing a BWA index

Outputs:

- Tuple with sample name and the BAM containing aligned reads

Code:


```
process bwa_align_single {
  container "quay.io/fhcrc-microbiome/bwa:bwa.0.7.17__bcw.0.3.0I"

  input:
  tuple val(sample_name), file(input_fastq)
  file genome_index
  
  output:
  tuple val(sample_name), file("${sample_name}.bam")

  """
#!/bin/bash
set -e

echo Unpacking ${genome_index}
tar xvf ${genome_index}

echo "Running BWA"
bwa mem \
  -t ${task.cpus} \
  ${genome_index.name.replaceAll(/.tar/, "")} \
  ${input_fastq} \
  | samtools view -b -F 4 -o ${sample_name}.bam

echo Done aligning ${sample_name}.bam

    """

}
```