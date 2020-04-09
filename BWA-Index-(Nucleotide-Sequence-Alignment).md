Description:

- Create a BWA index from a FASTA file input

Tool:

- Repository: [https://github.com/lh3/bwa](https://github.com/lh3/bwa)
- Container: [quay.io/fhcrc-microbiome/bwa](https://quay.io/repository/fhcrc-microbiome/bwa?tag=latest&tab=tags)

Authors:

- Tool Author: [Heng Li](https://scholar.google.com/citations?user=HQv0p0kAAAAJ&hl=en)
- Module Author: Samuel Minot, Ph.D.

Inputs:

- FASTA file

Outputs:

- Tarball containing the BWA index

Code:

```
process index {

  container "quay.io/fhcrc-microbiome/bwa:bwa.0.7.17__bcw.0.3.0I"

  input:
  file genome_fasta
  
  output:
  file "${genome_fasta}.tar"
  
  """
#!/bin/bash
set -e

echo "Indexing ${genome_fasta}"
bwa index ${genome_fasta}

echo "Tarring up indexed genome"
tar cvf ${genome_fasta}.tar ${genome_fasta}*
echo "Done"
  """

}
```