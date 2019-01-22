# MetaMultiSKAT R-package

This R-package tests for rare-variant association tests with multiple phenotypes by meta-analysis across multiple studies. The functions aggregate variant-phenotype score statistic in a particular region/gene and computes corresponding asymptotic
p-values.

# Overview

In this vignette we display an elementary workflow to obtain MetaMultiSKAT test results (omnibus and with pre-specified kernel)

The first step is to save the summary-statistics for each study.
```
library(MetaMultiSKAT)
data(MultiSKAT.example.data)
attach(MultiSKAT.example.data)

### Create null model
obj.null <- MultiSKAT_NULL(Phenotypes,Cov)

### Perform a MultiSKAT Phenotype-Kernel: PhC; Genotype-Kernel: SKAT
out1 <- MultiSKAT(obj.null,Genotypes,Sigma_p = cov(Phenotypes),verbose = FALSE)

S1 <- MetaMultiSKAT:::Extract.Test.Info(obj.null,Genotypes)
MetaMultiSKAT:::save.Meta.Files(S1,"S1",study = "1")
```