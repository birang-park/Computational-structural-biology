# AI_study_computational_structural_biology

## Introduction

A paper-driven learning portfolio in computational structural biology, biophysics, bioinformatics, and artificial intelligence. This project connects foundational scientific principles with modern research through small, reproducible Python implementations.

## Learning objectives

- Understand protein structure, sequence, evolution, and molecular interactions.
- Develop mathematical and physical foundations for computational biology.
- Implement core algorithms and evaluate their limitations.
- Explore protein structure prediction, molecular docking, binding affinity prediction, and generative protein design.
- Build reproducible research workflows using Git and GitHub.

## Roadmap

| Status | Project | Topic | Core concepts |
| --- | --- | --- | --- |
| Completed | 01 | Protein Structure Representation | PDB parsing, distance matrix, contact map |
| Planned | 02 | Structural Alignment | RMSD, rotation, SVD, Kabsch |
| Planned | 03 | Protein Geometry | Dihedral angles, Ramachandran plots |
| Planned | 04 | Sequence Alignment & Evolution | Dynamic programming, MSA, coevolution |
| Planned | 05 | Protein Energetics | Potential energy, force fields |
| Planned | 06 | Protein Dynamics | MD, normal modes, PCA |
| Planned | 07 | Binding Thermodynamics | Kd, free energy, entropy |
| Planned | 08 | Molecular Docking | Pose search, scoring, evaluation |
| Planned | 09 | Molecular Machine Learning | Descriptors, regression, validation |
| Planned | 10 | Graph Neural Networks | Graph representation, message passing |
| Planned | 11 | Transformer & Protein Language Models | Attention, embeddings |
| Planned | 12 | Protein Structure Prediction | AlphaFold2, ESMFold, confidence metrics |
| Planned | 13 | Generative AI & Protein Design | ProteinMPNN, RFdiffusion, AlphaFold3 |
| Planned | 14 | AI Affinity & Pose Prediction | BA-Pred, RMSD-Pred, benchmarking |
| Planned | 15 | Independent Research | Hypothesis, validation, reproducibility |

## Project 01. Protein Structure Representation

**Status:** Completed (distance matrix and contact map implementation).

### Objectives

- Extract C-alpha coordinates from PDB structures.
- Calculate pairwise distance matrices.
- Generate residue contact maps.
- Establish the foundations for molecular graph representation.

### Dataset

PDB ID: 3BTA (dataset recorded in the original project README). Future implementation exercises will use public, non-toxin model proteins such as lysozyme and ubiquitin.

### Methods

BioPython, NumPy, Pandas, and Matplotlib.

## Selected reading list

### Foundations

- Kabsch (1976). A solution for the best rotation to relate two sets of vectors. https://doi.org/10.1107/S0567739476001873
- Ramachandran et al. (1963). Stereochemistry of polypeptide chain configurations. https://doi.org/10.1016/S0022-2836(63)80023-6
- Needleman and Wunsch (1970). A general method applicable to the search for similarities in the amino acid sequence of two proteins. https://doi.org/10.1016/0022-2836(70)90057-4
- Tirion (1996). Large amplitude elastic motions in proteins from a single-parameter, atomic analysis. https://doi.org/10.1103/PhysRevLett.77.1905
- Trott and Olson (2010). AutoDock Vina. https://doi.org/10.1002/jcc.21334

### Machine learning and modern protein science

- Gilmer et al. (2017). Neural Message Passing for Quantum Chemistry. https://proceedings.mlr.press/v70/gilmer17a.html
- Vaswani et al. (2017). Attention Is All You Need. https://arxiv.org/abs/1706.03762
- Jumper et al. (2021). Highly accurate protein structure prediction with AlphaFold. https://doi.org/10.1038/s41586-021-03819-2
- Lin et al. (2023). Evolutionary-scale prediction of atomic-level protein structure with a language model. https://doi.org/10.1126/science.ade2574
- Dauparas et al. (2022). Robust deep learning-based protein sequence design using ProteinMPNN. https://doi.org/10.1126/science.add2187
- Watson et al. (2023). De novo design of protein structure and function with RFdiffusion. https://doi.org/10.1038/s41586-023-06415-8
- Abramson et al. (2024). Accurate structure prediction of biomolecular interactions with AlphaFold 3. https://doi.org/10.1038/s41586-024-07487-w
- Sim and Lee (2026). BA-Pred and RMSD-Pred. https://doi.org/10.1021/acs.jcim.5c02591

## Learning workflow

Each project follows a paper-to-code workflow: research question, paper review, mathematical or physical background, Python implementation, validation, interpretation, and Git commit.

## Reproducibility and limitations

This is an educational portfolio, not a claim of full reproduction of published models. Planned projects are not completed results. Implementations should document data sources, software dependencies, assumptions, and limitations. No confidential workplace data will be included. The reading list is a starting point and will evolve with new research.

English | [한국어](README_KR.md)