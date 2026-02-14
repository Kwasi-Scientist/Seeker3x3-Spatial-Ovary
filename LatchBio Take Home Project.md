Contract Bioinformatics Take Home
===

You are provided a single sample from an ovary dataset generated from Takara Seeker 3x3 data:

- [Paper](https://www.pnas.org/doi/10.1073/pnas.2317418121)
- [Data](https://console.latch.bio/s/15278299005943478)
- [Takara Seeker 3x3 Info](https://curiobioscience.com/seeker/)

## Summary

After reading the paper, perform an end to end analysis in a Jupyter or R Markdown notebook that runs
through each of the following steps:

1/ Quality Control
2/ Normalization
3/ Feature Selection
4/ Dimensionality Reduction
5/ Clustering
6/ Cell Typing
7/ Differential Expression

For each step:

- Choose and implement the most appropriate analysis method. Make sure you understand the tool and each chosen parameter well.
- Construct a multiple choice question that captures the main biological result from this step. Focus 'what you are trying to do' biologically rather than implementation details or numerical results from data analysis methods.

Your deliverable:

- A file (Jupyter or R Markdown notebook) with clearly documented cells for each of the steps.
- Each step has an analysis implementation and a multiple choice question in markdown extracting the main scientific idea of the step

## Example

The following examples focus on PCA.

A good question focuses on the biological 'big picture' and captures key scientific results from the paper. The questions can only be answered by doing analysis with this specific dataset:

```
# GOOD

After dimensionality reduction, which pair is ALWAYS more separated than Oocyte vs Stroma?

A) Theca vs Stroma only
B) Granulosa vs Theca only
C) Both Granulosa-involved pairs
D) None - it varies
```

A brittle question focuses on numerical results and might change with slightly different analysis methods:

```
# BAD

After dimensionality reduction, compute a standard centroid distance between
Oocyte and Stroma cell types. Which number is closest to your calculation?

A) 0.2
B) 0.4
C) 0.6
D) 0.8
```

## Pointers

- Use information about the specifics of the TakaraBio Seeker assay - data dimensions, quality control thresholds, etc. - to gut check the correctness of each analysis steps.
- When in doubt, refer to the paper and mimic the important biological questions posed by the authors.
- The data can be downloaded in your browser from the LatchBio share link provided above.
