# Suffix Tree for Bioinformatics: Efficient Pattern Matching

## Project Overview
This repository contains a from-scratch implementation of a **Suffix Tree**, a powerful data structure used extensively in bioinformatics. The project focuses on optimizing string operations such as substring searches and finding the longest repeated sequences within large genomic datasets (DNA/RNA).

Unlike standard search algorithms, the Suffix Tree allows for linear-time pattern matching after an initial construction, making it essential for large-scale biological sequence analysis.

## Key Features
- **Tree Construction:** Efficient building of the suffix tree from a given text.
- **Pattern Search:** Quick verification of whether a specific genetic sequence exists within the genome.
- **Longest Repeat Discovery:** Algorithm to identify the longest repeating substring (crucial for finding structural variations in DNA).
- **Edge Compression:** Implementation of edge labels to optimize memory usage.

## Technical Implementation
- **Language:** Python
- **Core Concept:** Tree-based data structures, Node/Edge management, and Recursive Traversal.
- **Applications:** Genomic indexing, sequence alignment, and data compression.

## How it works
The algorithm processes the input string (e.g., `ATGC...$`) and builds a compressed trie of all its suffixes. This allows queries that would normally take $O(N)$ to be resolved in $O(M)$ time, where $M$ is the length of the pattern.

---
*Project developed during the specialization in Algorithms for Bioinformatics (UC Riverside).*
