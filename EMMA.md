EMMA (Empathy Motions along fluctuation MAtrix) is a script which evaluates the degree mechanical coordination of proteins and/or complexes, in order to define long range communication networks that can be described by internal structural flexibilities [1].

The example input and output files presented in this wiki page can be found in the _demo_ folder.

[1] Corrada D, Morra G, Colombo G. J Phys Chem B. 2013 Jan 17;117(2):535-52

***

## 1. Installing the required libraries

Prior to use EMMA you need to install the following softwares:

* [GROMACS v4.0.7](http://www.gromacs.org/) or higher
* [GnuPlot 4.4.4](http://www.gnuplot.info/) or higher
* [R v2.10.0](http://www.r-project.org/) or higher

EMMA also requires the following libraries

R packages: 

* [cluster](http://cran.r-project.org/web/packages/cluster/index.html)
* [clValid](http://cran.r-project.org/web/packages/clValid/index.html)
* [RColorBrewer](http://cran.r-project.org/web/packages/RColorBrewer/index.html)
* [RankAggreg](http://cran.fhcrc.org/web/packages/RankAggreg/index.html)

Perl packages

* [Statistics::Descriptive](http://search.cpan.org/~shlomif/Statistics-Descriptive-3.0607/lib/Statistics/Descriptive.pm)
* [Memory::Usage](http://search.cpan.org/dist/Memory-Usage/lib/Memory/Usage.pm)

## 2. Preparation of the input files

The output results are strongly influenced by how the trajectory file is generated. It is suggested to consider only the equilibrated part of your MD, e.g. discarding the first nanoseconds of simulation. Moreover, the trajectory should be checked for periodic boundary conditions artifacts:

    $ trjconv -f traj.trr -s topol.tpr -b 2000 -pbc nojump -o traj.xtc

The main input files required by EMMA are a trajectory file _traj.xtc_ and a topology file _topol.tpr_. EMMA offers several way of sampling snapshots from the trajectory file, depending on the sampling mode selected the script needs additional input files. The file _rmsd.xpm_ is a RMSD matrix obtained from `g_rms` command selecting the group "C-alpha" for calculation:

    $ g_rms -f traj.xtc -s topol.tpr -m

The file _cluster.log_ is the clustering log file obtained from `g_cluster` selecting the group "C-alpha" for calculation:

    $ g_cluster -f traj.xtc -s topol.tpr -method gromos -cutoff 0.2

**WARNING:** in some cases EMMA requires very demanding computations. Even it depends on specific hardware requirements, it is suggested to use trajectory files that not exceed 1,000 timeframes.

## 3. Sampling modes

### 3. 1. Equally distributed snapshots

The `-s` option allows you to sample X snapshots equally spanned along the entire trajectory:

    $ EMMA.reloaded.pl -s 500

In this example, the related log file tells you that one snapshot have been sampled every 2.00 timeframes:

    *** START [sampling] [2014/05/01 17:50:54] ***
    500 snapshot(s) skipping 2.00 timeframes
    *** STOP [sampling] [2014/05/01 17:50:58] ***
    resident: 0.220 MB      shared: 0.088 MB        stack: 0.000 MB
    [...]

### 3. 2. Neighborhood of the best medoid

The `-t` option select those snapshots within X nm of RMSD from the reference structure of the most populated cluster previously obtained with `g_cluster` command:

    $ EMMA.reloaded.pl -t 0.2

The log file specify how many timeframes fall within the RMSD threshold:

    *** START [samplecluster] [2014/05/01 17:43:53] ***
    reference snapshot for the 1st cluster: 38240
    838 snapshot(s) found within 0.200 RMSD
    0 snapshot(s) found out of cluster
    *** STOP [samplecluster] [2014/05/01 17:43:59] ***
    resident: 38.852 MB     shared: 0.096 MB        stack: 0.000 MB
    [...]

### 3. 3. The driven mode

This mode (`-d` option) uses a built-in script (RAGE - Rage Against G_clustEr) to perform a cluster analysis in order to select the optimal subset of snapshots:

    $ EMMA.reloaded.pl -d

The output of the log file shows the specific commandline passed to RAGE:

    *** START [driven] [2014/05/01 17:39:58] ***
    RAGE command "/home/korda/RICEDDARIO/EMMA/RAGE/bin/RAGE.pl -min 6 -max 14 -clust complete -dist manhattan -file ../rmsd.xpm"
    Optimal clustering is composed of 8 clusters
    == CLUSTER 4 (83 timeframes) ==
    Average silhouette: 0.652
    Best timeframe [29920] (sil: 0.795)
    *** STOP [driven] [2014/05/01 17:41:54] ***
    resident: 38.700 MB     shared: 0.080 MB        stack: 0.000 MB
    [...]

The file _RAGE.cluster.log_ lists how the timeframes have been clustered:

    *** RAGE - Rage Against G_clustEr ***
    Optimal clustering is composed of 8 clusters
    Best cluster is CLUSTER 4
    
    == CLUSTER 1 (185 timeframes) ==
    Average silhouette: 0.565
    Best timeframe [12720] (sil: 0.735)
    [10000  10040  10080  10120  10160  10200  10240  10280  10320]
    
    [...]
    
    == CLUSTER 2 (146 timeframes) ==
    Average silhouette: 0.515
    Best timeframe [19720] (sil: 0.740)
    [17400  17440  17480  17520  17560  17600  17640  17680  17720]
    
    [...]

The output of the hierarchical clustering will be shown by the file _dist.matrix.png_:

![dist.matrix.png](https://github.com/dcorrada/RICEDDARIO/blob/master/EMMA/demo/outputs/dist.matrix.png)

The rank aggregation algorithm suggests the best number of clusters, ie at what height the dendrogram should be pruned (file _RankAggreg.png_):

![RankAggreg.png](https://github.com/dcorrada/RICEDDARIO/blob/master/EMMA/demo/outputs/RankAggreg.png)

The file _cluster.summary.csv_ lists the tabulated values of the criteria adopted to process the cluster analysis:

    "CLUSTERS";"Connectivity";"Dunn";"Silhouette";"mean_sil";"kMAX_sil";"kMAX_elems"
    "6";"166.995634920635";"0.0970314926774485";"0.26930059832868";"0.526359963241563";"0.374798003423244";"205"
    "7";"178.750793650794";"0.105640934190163";"0.258254231192702";"0.522873895929558";"0.395750549524569";"188"
    "8";"255.130555555556";"0.108158687515487";"0.20278993314938";"0.516825911314807";"0.565381185096619";"185"
    "9";"294.505158730159";"0.0853035928113711";"0.152298411958711";"0.504317590811738";"0.421277322228201";"146"
    "10";"309.314682539683";"0.0873295400144987";"0.156116092762151";"0.495579120435667";"0.340268991485079";"140"
    "11";"312.028174603175";"0.088242611033177";"0.155841972450141";"0.497009057754741";"0.52804847039954";"137"
    "12";"316.365079365079";"0.0970990799178768";"0.172631423765422";"0.484368067579091";"0.3719596108284";"122"
    "13";"318.463095238095";"0.102396837361474";"0.171777214768714";"0.483448837956239";"0.328429577513464";"109"
    "14";"324.926984126984";"0.109029200819673";"0.166394772660723";"0.487075667466637";"0.391048188389784";"96"

For more information read also the following paper:

> Pihur V, Datta S, Datta S.
> RankAggreg, an R package for weighted rank aggregation.
> BMC Bioinformatics. 2009 Feb 19;10:62. doi: 10.1186/1471-2105-10-62
> PubMed PMID: 19228411; PubMed Central PMCID: PMC2669484.

## 4. The post-processing workflow

The typical workflow of EMMA is described as follows:

    *** EMMA ***

    I- [2014/05/01 17:50:54] sampling trajectory (500 snapshots)...
    I- [2014/05/01 17:50:58] processing average distance matrix...
    I- [2014/05/01 17:52:23] processing signal-to-noise ratio matrix...
    I- [2014/05/01 17:53:43] performing diagonalization...
    I- [2014/05/01 17:53:44] selecting eigenvectors...
    I- [2014/05/01 17:53:58] processing minimal matrix...
    I- [2014/05/01 17:54:00] processing components distribution...
    I- [2014/05/01 17:54:00] calculating coordination value...
    I- [2014/05/01 17:54:00] calculating communication propensity...
    I- [2014/05/01 17:54:04] cleaning temporary files...

    *** AMME ***

After the aforementioned sampling of a subset of snapshots, the script computes the distance fluctuation DF matrix for every pair of residues. The DF values are computed taking into account the paired distance between Ca atoms.

In order to emphasize the coordinated motion the DF matrix is then eigen decomposed and only the most significant eigevectors will be collected. The log file lists the eigenvectors selected:

    [...]
    
    *** START [forecast] [2014/05/01 17:42:20] ***
    internal parameters (see [/home/korda/RICEDDARIO/EMMA/EMMA/lib/components.pl])
    $block_dim = 10; $overlap_thr = 0.50; $coverage_thr = 0.75
    eigenvectors cumulative coverage:
    [V001] 31.7%
    [V002] 48.8%
    [V004] 54.5%
    [V005] 65.4%
    [V006] 72%
    [V007] 76.4%
    [V010] 80.1%
    [V011] 84.1%
    *** STOP [forecast] [2014/05/01 17:42:35] ***
    resident: 8.444 MB      shared: 0.128 MB        stack: 0.000 MB
    
    [...]

Afterwards, the DF matrix will be reconstructed on the basis of the above selected eigenvectors:

![DF.matrix.png](https://github.com/dcorrada/RICEDDARIO/blob/master/EMMA/demo/outputs/DF.matrix.png)

In the file _DF.matrix.png_ the darker areas highlight the more mechanically coordinated regions of your proteins.

The long range mechanical coordination will be subsequently refined by plotting the communication propensity CP matrix:

![CP.matrix.png](https://github.com/dcorrada/RICEDDARIO/blob/master/EMMA/demo/outputs/CP.matrix.png)

The long range mechanical coordination threshold is specified with the `-cp` option (in Angstrom). Usually, in multidomain proteins, the cutoff value could be defined as the maximum length of the biggest domain.
