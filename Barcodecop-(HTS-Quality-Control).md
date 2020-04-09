Description:

- Enforce barcode match stringency and read quality in demultiplexed MiSeq reads.

Tool:
- Repository: [github.com/nhoffman/barcodecop](https://github.com/nhoffman/barcodecop)
- Container: [quay.io/fhcrc-microbiome/barcodecop:barcodecop_0.5.3](https://quay.io/repository/fhcrc-microbiome/barcodecop?tab=tags)

Authors:
- Tool Author: Noah Hoffman, M.D.
- Module Author: Jonathan Golob, M.D./Ph.D.
- Module Contributor: Samuel Minot, Ph.D.

Inputs:

- Paired-end FASTQ data, both the fragment insert reads _and_ the index reads. Input is formatted as a tuple containing the specimen name, read 1, read 2, index read 1, and index read 2.

Outputs:
- Channel with a tuple of specimen name, read 1, and read 2 (after filtering by barcodecop)

Code:

```
process barcodecop {
    tag "Validate barcode demultiplexing for WGS reads"
    container "quay.io/fhcrc-microbiome/barcodecop:barcodecop_0.5.3"

    input:
        tuple specimen, file(R1), file(R2), file(I1), file(I2)

    output:
        tuple specimen, file("${R1}.bcc.fq.gz"), file("${R2}.bcc.fq.gz")

"""
#!/bin/bash

set -e

echo "Running barcodecop on ${R1}"
barcodecop \
${I1} ${I2} \
--match-filter \
-f ${R1} \
-o OUTPUT_R1.fq.gz
echo "Done"

echo "Renaming output file to ${R1}.bcc.fq.gz"
mv OUTPUT_R1.fq.gz ${R1}.bcc.fq.gz
echo "Done"

echo "Running barcodecop on ${R2}"
barcodecop \
${I1} ${I2} \
--match-filter \
-f ${R2} \
-o OUTPUT_R2.fq.gz
echo "Done"

echo "Renaming output file to ${R2}.bcc.fq.gz"
mv OUTPUT_R2.fq.gz ${R2}.bcc.fq.gz
echo "Done"
"""
}
```