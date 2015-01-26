DONKEY (DO Not use KnimE Yet) is a script for performing a full docking workflow using the software tool offered from the [Schrodinger suite](http://www.schrodinger.com/) (the current version has been tested on Schrodinger suite 2014).

## Requirements

* [Schrodinger suite](http://www.schrodinger.com/)
* [R v2.10.0](http://www.r-project.org/) or higher

EMMA also requires the following Perl libraries

* [Statistics::Descriptive](http://search.cpan.org/~shlomif/Statistics-Descriptive-3.0607/lib/Statistics/Descriptive.pm)
* [Text::CSV](http://search.cpan.org/~makamaka/Text-CSV-1.32/lib/Text/CSV.pm)

## Launching the script

DONKEY needs a list of input files to be provided, an example of them could be retrieved downloading the tarball provided at

[https://dl.dropboxusercontent.com/u/12457820/github/tarballs/DONKEY.infiles.tar.gz](https://dl.dropboxusercontent.com/u/12457820/github/tarballs/DONKEY.infiles.tar.gz)

The following files must be present in the current path where DONKEY will be launched:

* a `.maegz` file containing the library of ligands that have to be docked, DONKEY does not check if the topologies of the molecules are correct, so you need to prepare them previously with an appropriate conformational search job using the [MacroModel](http://www.schrodinger.com/MacroModel/) software;

* one ore more `.pdb` files containing the receptor molecule; DONKEY was written to perform an _ensemble docking_ strategy, so also several pdb of the same receptor (e.g. different snapshots deriving from an MD simulation) can be submitted;

* a `.mae` file containing a reference complex structure (receptor + ligand) on which the receptor molecule can be structurally aligned;

* a `.sbc` substructure file, where specific constraints can be defined during minimization steps;

* a `.grid` file defining the shape and the sizes of the grid box.

For each calculation step DONKEY will create a new folder in which the output files are stored. For some steps there are also present: 

* the related log files;

* a `SUMMARY.csv` file where the relevant data from the log files are collected;

* an `intermediate.tar.gz` tarball where the input files from the previous step and/or intermediate files are stored.

## The (ensemble) docking protocol

**NOTE:** the docking protocol followed by DONKEY requires a particular assumption. A reference complex is needed, in other terms the structure of an homologous protein that shares a similar binding site to that of the receptor molecule on which the ligands will be docked. Such reference complex should be provided by an input file in `.mae` format.


### 1. Preparing models

Schrodinger module: [Protein Preparation Wizard](http://www.schrodinger.com/Protein-Preparation-Wizard/)

In this step the receptor molecule(s) (in `.pdb` format) is structurally aligned to the reference structure complex. Afterwards, the receptor molecule(s) will be protonated, no preliminary minimization of the prepared structure will be done.

Subsequently, the ligand of the reference structure will be inserted in the binding site of the prepared receptor(s); the atomic coordinates of the ligand are needed for the correct placement of the grid box in the following steps.

### 2. Pre-docking minimization

Schrodinger module: [MacroModel](http://www.schrodinger.com/MacroModel/)

The complexed prepared structure(s) is minimized with 1.500 steps of TNCG method, using implicit water and the forcefield _OPLS_2005_. The minimization procedure could be refined using a multi-shell approach. The `.sbc` file contains the ASL regular expressions for the selection of those atoms belonging to each shell:

    ASL1       0 ( ( fillres within 5 ( mol.entry 2 ) ) AND NOT ( backbone ) )
    ASL2 200.000 ( ( fillres within 5 ( mol.entry 2 ) ) AND ( backbone ) )
    ASL2 500.000 ( ( fillres within 7 ( mol.entry 2 ) ) AND NOT ( fillres within 5 ( mol.entry 2 ) ) )
    ASL2  -1.000 ( ( mol.entry 1 ) AND NOT ( fillres within 7 ( mol.entry 2 ) ) )

In this case no restraint is applied to the ligand and to the sidechain of residues within 5 A of distance, while the backbone atoms are constrained. A stronger constraint is applied to those residues that fall in a shell between 5 and 7 A, while the remaining residues are restrained.

**NOTE:** if your ligands are extended coniugated aromatic systems it is suggested to use the `--planarize` option to enforce the planarity of aromatic rings during minimization:

    $ DONKEY.pl --planarize

### 3. Grid setting

Schrodinger module: [Glide](http://www.schrodinger.com/Glide/)

The minimized complex(es) is emptied of its reference ligand previously introduced and the grid box is built. The shape and size of the grid are defined by a `.grid` plain text file the contains **only** the following keywords of a typical run input file for Glide:

    INNERBOX 10, 10, 10
    ACTXRANGE 22.000000
    ACTYRANGE 22.000000
    ACTZRANGE 22.000000
    OUTERBOX 22.000000, 22.000000, 22.000000

In this example a cubic grid of 22 A edge is defined. The center of the grid (ie the `GRID_CENTER` keyword) is defined through the calculation of the centroid from the atomic coordinates of the reference ligand inserted previoiusly.

### 4. Docking

Schrodinger module: [Glide](http://www.schrodinger.com/Glide/)

The docking job is performed using the GlideXP approach, only the best ranked poses per ligand will be selected. In the context of adopting an _ensemble docking_ approach the best poses from each initial `.pdb` model are returned.

A prototype of the run input file that it is submitted to the Glide software is as follows:

    POSES_PER_LIG 1
    POSTDOCK NO
    WRITE_RES_INTERACTION YES
    WRITE_XP_DESC YES
    USECOMPMAE YES
    MAXREF 800
    RINGCONFCUT 2.500000
    GRIDFILE model-grid-lig.zip
    LIGANDFILE input_ligands.maegz
    PRECISION XP

### 5. Post-docking minimization

Schrodinger module: [MacroModel](http://www.schrodinger.com/MacroModel/)

A further minimization step on the complexes containing the best poses is performed using the same criteria adopted in step 2.

### 6. Rescoring the poses

Schrodinger module: [Prime](http://www.schrodinger.com/Prime/)

The best poses will be rescored on the basis of the dG bind calculated by the means of the MM-GBSA approach (refined accordingly to the specific method used by the Prime software). By default Prime also performs a preliminary structural optimization of the complex, if you want to calculate the energy "in place" you have to specify the `--freeze` option:

    $ DONKEY.pl --freeze
