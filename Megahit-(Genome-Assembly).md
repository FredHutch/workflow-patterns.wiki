Description:

- Perform de _de novo_ assembly from paired-end FASTQ data

Tool:

- Repository: [https://github.com/voutcn/megahit](https://github.com/voutcn/megahit)
- Container: [BioContainers](https://biocontainers.pro/#/tools/megahit)

Authors:

- Publication: [MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph](https://www.ncbi.nlm.nih.gov/pubmed/25609793)
- Module Author: Samuel Minot, Ph.D.

Inputs:

- Tuple with specimen name, read 1 in FASTQ format, and read 2 in FASTQ format

Outputs:

- Tuple with specimen name, contigs in FASTA format, and a log file

```
// De novo assembly
process assembly {
    container "quay.io/biocontainers/megahit:1.2.9--h8b12597_0"

    input:
        tuple specimen, file(R1), file(R2)
    
    output:
        tuple specimen, file("${specimen}.contigs.fasta.gz"), file("${specimen}.megahit.log")
    
"""
#!/bin/bash

set -e 

date
echo -e "Running Megahit\\n"

megahit \
    -1 ${R1} -2 ${R2} \
    -o OUTPUT \
    -t ${task.cpus}

date
echo -e "\\nMaking sure output files are not empty\\n"
[[ \$(cat OUTPUT/final.contigs.fa | wc -l) > 0 ]]

date
echo -e "\\nRenaming output files\\n"

mv OUTPUT/log "${specimen}.megahit.log"

# Add the specimen name to the contig name
cat OUTPUT/final.contigs.fa | sed 's/>/>${specimen}__GENE__/' | sed 's/ /__/g' | gzip -c > "${specimen}.contigs.fasta.gz"

date
echo -e "\\nDone\\n"
"""
}
```