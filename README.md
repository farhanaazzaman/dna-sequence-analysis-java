# DNA Sequence Analysis System

A Java Swing desktop application for managing genomic DNA sequence records, computing sequence metrics (length and GC content percentage), persisting data to text files, and loading FASTA sequence files

## Features
- **Add, Search, Update & Delete:** Manage DNA sequence records (Sequence ID, Organism Name, Raw Sequence, Chromosome Number, Length, and GC Content %) in an interactive table.
- **FASTA File Import:** Load sequences from FASTA files directly into the input fields for quick review and table insertion.
- **File Persistence:** Automatically loads records from `dna_sequences.txt` at startup and saves updates back to the file.
- **Input Validation:** Checks for empty fields, ensures chromosome numbers are positive integers, and verifies that DNA sequences contain only valid bases (`A`, `T`, `C`, `G`).
- **Model Organisms:** Includes quick selection for *Homo sapiens*, *Escherichia coli*, *Drosophila melanogaster*, *Mus musculus*, and *Saccharomyces cerevisiae*.

## Repository Contents
- `DNASequence.java` — Data model encapsulating sequence attributes and calculating length and GC content.
- `DNASequenceApp.java` — Java Swing GUI, CRUD/search logic, validation, file I/O, and FASTA loader.
- `dna_sequences.txt` — Stored sequence records loaded on startup.
- `Homo sapiens insulin mRNA sequence.txt` — Sample human insulin mRNA sequence data.

## How to Run
1. Compile the Java source files:
   ```bash
   javac -d . DNASequence.java DNASequenceApp.java
