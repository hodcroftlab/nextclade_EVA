# Enterovirus A dataset with reference G-10

| Key                  | Value                                                                 |
|----------------------|-----------------------------------------------------------------------|
| authors              | Nadia, Emma, [ENPEN](https://escv.eu/european-non-polio-enterovirus-network-enpen/)                                                 |
| name                 | Enterovirus A                                                      |
| reference            | [NC_001612.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_001612.1)         |
| workflow             | https://github.com/...                          |
| path                 | `TBD`                                                                 |
| clade definitions    |  e.g., A–C                                                                  |

## Scope of this dataset

Based on the full genome sequence, this dataset uses the NC_001612.1 reference sequence (<GenBank Link>), originally isolated in 1952. It provides a framework for quality control, clade assignment, and mutation calling.

***Note:** The official RefSeq or reference sequence is substantially diverged from currently circulating strains. This is common for many enterovirus datasets, in contrast to some other virus datasets (e.g., seasonal influenza) where the reference is updated more frequently to match recent sequences.*

To address this, the dataset is *rooted* on a Static Inferred Ancestor — a phylogenetically reconstructed ancestral sequence near the tree root. This provides a stable reference point that can be used, optionally, as an alternative for mutation calling.

## Features

This dataset supports:

- Assignment of genotypes
- Phylogenetic placement


## Reference types

This dataset includes several reference points used in analyses:
- *Reference:*: RefSeq or similarly established reference sequence.

- *Parent:* The nearest ancestral node of a sample in the tree, used to infer branch-specific mutations.

- *Clade founder:* The inferred ancestral node defining a clade (e.g., A2, B3). Mutations "since clade founder" describe changes that define that clade.

- *Static Inferred Ancestor:* Reconstructed ancestral sequence inferred with an outgroup, representing the likely founder of <your EV>. Serves as a stable reference.

- *Tree root:* Corresponds to the root of the tree, it may change in future updates as more data become available.

All references use the coordinate system of the Fermon sequence.

## Issues & Contact
- For questions or suggestions, please [open an issue](https://github.com/enterovirus-phylo/dataset-template-inferred-root/issues).

## What is a Nextclade dataset?

A Nextclade dataset includes the reference sequence, genome annotations, tree, clade definitions, and QC rules. Learn more in the [Nextclade documentation](https://docs.nextstrain.org/projects/nextclade/en/stable/user/datasets.html).