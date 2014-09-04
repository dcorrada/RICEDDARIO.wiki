ISABEL (ISabel is Another BEppe Layer) is a Perl script which offers an automated pipeline for:

1. performing MM-GBSA calculation from a structure file;
2. calculating the interaction energy matrix through Energy Decomposition Analysis;
3. extracting the energetic determinants through the Principal Component Analysis over the interaction energy matrix.

***

## 1. Installing the required libraries

Prior to use ISABEL you need to install the following softwares:

* [AMBER12 plus AMBERTools] (http://ambermd.org) or higher
* [GnuPlot 4.4.4](http://www.gnuplot.info/) or higher
* [R v2.10.0](http://www.r-project.org/) or higher

Perl packages

* [Statistics::Descriptive](http://search.cpan.org/~shlomif/Statistics-Descriptive-3.0607/lib/Statistics/Descriptive.pm)

## 2. Preparation of the input files
By default, ISABEL needs only a structure file in PDB format with few refinement. First of all the structure file must be **correctly protonated**. For example, in this way the script is able to distinguish the proper histidine tautomers. In addition **the residue IDs should be numerated continuously** from _1_ (the N-term residue of the first domain) to _X_ (the C-term residue of the last domain). Also **the chain IDs should be sorted alphabetically**.

### 2. 1. Submitting a complex with small molecule
ISABEL support small molecule complexes by using the option `-lig`:

    $ ISABEL.pl receptor.pdb -lig ligand

It should be noted that the protein structure file `receptor.pdb` must be provided **without the ligand molecule**.
The option `-lig ligand` defines a prefix for identifying two related input files:

* the structure file in MOL2 format (e.g. `ligand.mol2`);
* the topology file (e.g. `ligand.frcmod`).

The ligand files could be created with the AMBERTools following commands:

    $ antechamber -i lig_h.pdb -fi pdb -o ligand.mol2 -fo mol2 -c bcc -s 2
    $ parmchk -i ligand.mol2 -f mol2 -o ligand.frcmod

The file `lig_h.pdb` is the raw structure file of the ligand, with hydrogens.

## 3. The workflow

### 3.1 Pre-processing steps

Before the effective calculations the input files will be pre-processed according to the following steps:

1. The protein receptor file will be converted in a specific format compliant with the AMBER software (e.g.: finding the terminal residues; HIS be converted in HIE, HID or HIP according to the prootnation state; etc.).

2. The protein will be solvatated with TIP3P water model, in a truncated octahedron box of 10 A of distance. The system will be neutralized with Na+ or Cl- counterions. In case of the presence of a ligand, the small molecule complex will built. The forcefield could be chosen with `-forcefield` option.

3. The system will be energetically minimized with 1500 steps of steepest descentmetho plus 500 of coniugated gradient method. A position restraint of 120 kcal/molA will be applied to the protein backbone atoms and the whole ligand.

MM-GBSA calculation will be performed using the AMBERTools program _MMPBSA.py_. ISABEL use a default input script:

    Input file for GB calculation
    &general
     verbose = 2,
     entropy = 0,
     keep_files = 0,
    /
    &gb
     igb = 5,
     saltcon = 0.154,
    /
    &decomp
     csv_format = 0,
     dec_verbose = 3,
     idecomp = 3,
    /

associated with the command like this:

    $ MMPBSA.py -O -i MMGBSA.in -sp solvated.prmtop -cp dry.prmtop -y MD.mdcrd

### 3.2. Energy Decomposition Analysis, the BRENDA module

BRENDA (BRing the ENergy, ya damned DAemon!) is a script for capturing the main determinants from the stabilization energy of a protein. It is called internally by ISABEL but it can be also used as a standalone tool.
It takes as an input the tabulated values obtained by the Energy Decomposition Analysis from MM-GBSA calculations. Such values will constitute the pairwise interaction energy matrix.
The interaction energy matrix values include the energy terms derived from solvation energy and pairwise electrostatic and van der Waals interactions. Intramolecular type 1-4 interaction are excluded from the calculation. From the diagonalization of this matrix the most representative eigenvectors will be collected.

## 4. The output files
ISABEL produce as a result the following files:

* `ISABEL.log` the log file;

* `ISABEL.minimized.pdb` a structure file of the solvated minimized system;

* `FINAL_RESULTS_MMPBSA.dat` the summary file of the MM-GBSA calculation;

* `FINAL_DECOMP_MMPBSA.dat` the file resulting from pairwise energy decomposition;

* `BRENDA.IMATRIX.csv` the interaction energy matrix;

* `BRENDA.PROFILE.dat` the hotspot profile;

* `BRENDA.IMATRIX.png` summary image with the interaction energy matrix and hotspot profile.

![BRENDA.IMATRIX.png](https://dl.dropboxusercontent.com/u/12457820/GitHub/BRENDA.IMATRIX.png)

In the graphical representation of the interaction energy matrix the color 
ramp scale is defined within the option `-range`. The blue regions higlight stabilizing contributions while the red regions highlight destabilizing contributions to the overall stabilization energy (in kcal/mol).

The hotspot profile depicted below identify the residue most involved (energetic determinants or hotspot). An hotspot is defined if, among the selected eigenvectors, show a component value higher than a threshold calculated as _sqrt(1/totres)_. Each hotspot has a score related to the cumulated variance explained by the eigenvectors in which it belongs.

## 5. The BRENDA PPI version `BRENDAppi.pl`

**NOTE:** BRENDAppi works as a standalone tool, it is not yet implemented for ISABEL.

A variant of BRENDA was developed in order to perform the Energy Decomposition Analysis focused on the interfaces describing the protein-protein interactions (PPI). In particular, the PPI version of BRENDA is dedicated to extract such determinants that mostly contribute to the overall variation on the binding energy (and not the overall stabilization energy).

The input file deriving from the MM-GBSA calculation is slightly different, it could be obtained by running the following command:

    $ MMPBSA.py -O -i MMGBSA.in -sp solvated.prmtop -cp comp.prmtop -rp rec.prmtop -lp lig.prmtop -y MD.mdcrd

In this version the interaction energy matrix is calculated only for the non-bonded interactions between sidechains. Furthermore, the threshold value for identify an hotspot is based on the average of the component values of the considered eigenvector.

## 6. References

For further theoretical details and in order to use these programs please cite the following references:

* Tiana G, Simona F, De Mori G, Broglia R, Colombo G. Protein Sci. 2004;13(1):113-24
* Genoni A, Morra G, Colombo G. J Phys Chem B. 2012;116(10):3331-43
* Corrada D, Colombo G. J Chem Inf Model. 2013;53(11):2937-50
