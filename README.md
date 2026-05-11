# Protein Setup: PDB Analysis Suite

## Overview

**Protein Setup: PDB Analysis Suite** is a Python-based toolkit for preprocessing, analyzing, and manipulating Protein Data Bank (PDB) files. The program is designed for computational chemists, structural biologists, and molecular modelers who require a lightweight yet versatile command-line environment for structural analysis and PDB preparation.

The suite provides utilities for:

* Cleaning and organizing PDB files
* Structural and geometric analysis
* Stereochemical modifications
* Chain and residue manipulation
* Protonation-state editing
* Detection of structural inconsistencies

The program is particularly useful for preparing biomolecular systems for molecular dynamics (MD), QM/MM calculations, docking studies, and general structural analysis workflows.

---

# Features

## 🧹 File Preparation

### `tidy`

Clean PDB files by retaining only:

* `ATOM`
* `HETATM`
* `TER`

records.

Useful for preparing structures from downloaded or poorly formatted PDB files.

---

### `ter`

Insert `TER` records between non-bonded molecular groups.

---

### `terp`

Insert `TER` records at protein-appropriate chain discontinuities and missing residue locations.

---

### `renumber`

Renumber residues for continuity.

Supports:

* Uniform residue shifts
* Custom residue mapping

---

## 📐 Structural Analysis

### `rmsd`

Calculate Root Mean Square Deviation (RMSD) between two PDB structures.

---

### `charge`

Calculate the total molecular charge using partial charges stored in the last column of the PDB file.

---

### `chain`

Extract selected chains from a structure.

---

### `occ`

Identify alternative atom locations (`ALTLOC`) and optionally resolve occupancies.

---

### `short con`

Detect short interatomic contacts that may indicate:

* Steric clashes
* Incorrect protonation
* Bad geometries
* Modeling artifacts

---

## 📏 Geometric Calculations

### `dist`

Calculate the distance between two atoms.

---

### `ang`

Calculate bond angles between three atoms.

---

### `tor`

Calculate torsion/dihedral angles between four atoms.

---

## ⚙️ Stereochemical Modifications

### `ile`

Invert the Cβ stereochemistry of isoleucine residues:

* `S → R`

---

### `thr`

Invert the Cβ stereochemistry of threonine residues:

* `R → S`

---

### `his`

Customize histidine protonation states:

* `HIS → HID`
* `HIS → HIE`
* `HIS → HIP`

Useful for MD simulations and QM/MM calculations.

---

# Program Startup Information

Upon launching, the program:

1. Loads the specified PDB file
2. Analyzes structural contents
3. Reports:

* Number of atoms
* Number of amino acids
* Number of water molecules
* Number of hetero groups
* Hetero group details by chain and occurrence

---

# Example Startup Output

```text
===============================================================
              Protein Setup: PDB Analysis Suite
===============================================================

Number of atoms:              8421
Number of amino acids:         463
Number of water molecules:     812
Number of hetero groups:         4

Hetero Group Details:
  ZN  | Chains: A | Count: 1
  ATP | Chains: B | Count: 1
  SO4 | Chains: A | Count: 2
```

---

# Available Commands

| Command     | Description                   |
| ----------- | ----------------------------- |
| `tidy`      | Clean PDB file                |
| `rmsd`      | RMSD calculation              |
| `charge`    | Total charge calculation      |
| `chain`     | Chain extraction              |
| `dist`      | Interatomic distance          |
| `ang`       | Bond angle                    |
| `tor`       | Torsion angle                 |
| `ter`       | Insert TER records            |
| `terp`      | Protein-aware TER insertion   |
| `renumber`  | Residue renumbering           |
| `ile`       | Invert Ile stereochemistry    |
| `thr`       | Invert Thr stereochemistry    |
| `his`       | Histidine protonation editing |
| `occ`       | Alternative location analysis |
| `short con` | Short-contact detection       |
| `q`         | Quit program                  |

---

# Requirements

## Python Version

* Python 3.10 or newer recommended

---

## Standard Python Libraries Used

The current implementation uses only Python standard libraries:

```python
os
collections
datetime
```

No external dependencies are required for the core functionalities shown.

---

# Installation

The Linux executable (`protein_setup`) and Windows executable (`protein_setup.exe`) can be downloaded and used directly without installation of external dependencies.

For Linux systems:

```bash
chmod +x protein_setup
./protein_setup
```

For Windows systems:

```text
Double-click protein_setup.exe
```

---

# Example Usage

```bash
$ protein_setup
Enter the name of your PDB file: protein.pdb
```

Then select commands interactively:

```text
Enter a command: rmsd
```

---

# Intended Applications

The toolkit is suitable for:

* Molecular dynamics preparation
* QM/MM model preparation
* Protein structural analysis
* PDB cleanup and validation
* Stereochemical editing
* Educational purposes in structural biology and computational chemistry

---

# License

Free for academic use.

Citation is requested when using this software in published work.

---

# Authors

Developed by:

* Dr. Mehdi Irani
* Dr. Maryam Haji Dehabadi

---

# Version

```text
Protein Setup: PDB Analysis Suite
Version 01.01 (2026-05-05)
```

---

# Future Development

Planned future capabilities may include:

* Automatic protonation-state assignment
* Metal coordination analysis
* PDB repair utilities
* MM/QM region preparation
* ORCA and AMBER integration
* Advanced geometric analysis
* Hydrogen bond network analysis

---

# Acknowledgements

This software was developed for research and educational applications in:

* Computational chemistry
* Structural biology
* Molecular modeling
* QM/MM simulations
* Biomolecular simulations
