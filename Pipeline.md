# Overview

## Raw data

* `fastq.gz` files
* Paired-end
* `2 x 75` bp

## Alignment

```
kallisto quant \
    --index=$kallistoIdx \
    --output-dir=$kallistoDir/$cell \
    $fastqFolder/${cell}_1.fastq.gz \
    $fastqFolder/${cell}_2.fastq.gz
```

## Quality control

* `scater` (see [Resources](Resources))