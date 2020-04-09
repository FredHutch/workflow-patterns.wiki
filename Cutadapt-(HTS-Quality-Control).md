Description:

- Cutadapt finds and removes adapter sequences, primers, poly-A tails and other types of unwanted sequence from your high-throughput sequencing reads.

Tool:

- Webpage: [https://cutadapt.readthedocs.io/en/stable/](https://cutadapt.readthedocs.io/en/stable/)
- Citation: [http://dx.doi.org/10.14806/ej.17.1.200](http://dx.doi.org/10.14806/ej.17.1.200)
- Repository: [github.com/marcelm/cutadapt/](https://github.com/marcelm/cutadapt/)
- Container: [quay.io/fhcrc-microbiome/cutadapt](https://quay.io/repository/fhcrc-microbiome/cutadapt?tag=latest&tab=tags)

Authors:

- Tool Author: [Marcel Martin](https://scholar.google.com/citations?user=PMFOl6MAAAAJ&hl=en)
- Module Author: Jonathan Golob, M.D./Ph.D.
- Module Contributor: Samuel Minot, Ph.D.

Inputs:

- Tuple with sample name, read 1 (.fastq.gz format), and read 2 (.fastq.gz format)

Outputs:

- Tuple with sample name, trimmed read 1 file, trimmed read 2 file, and log file

Parameters:

- adapter_F: Forward adapter to trim
- adapter_R: Reverse adapter to trim

```
// Parameters
params.adapter_F = "CTGTCTCTTATACACATCT"
params.adapter_R = "CTGTCTCTTATACACATCT"


process cutadapt {
    tag "Trim adapters from WGS reads"
    container "quay.io/fhcrc-microbiome/cutadapt:cutadapt_2.3_bcw_0.3.1"

    input:
    tuple sample_name, file(R1), file(R2)

    output:
    tuple sample_name, file("${sample_name}_R1.noadapt.fq.gz"), file("${sample_name}_R2.noadapt.fq.gz"), file("${sample_name}.cutadapt.log")

"""
#!/bin/bash

set -e 

cutadapt \
-j ${task.cpus} \
-a ${params.adapter_F} -A ${params.adapter_R} \
-o ${sample_name}_R1.noadapt.fq.gz -p ${sample_name}_R2.noadapt.fq.gz \
${R1} ${R1} > ${sample_name}.cutadapt.log
"""
}
```