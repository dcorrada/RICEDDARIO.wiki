**WARNING:** for users who had already installed earlier version of riceddario (14.6 or previous) please modify the bashrc file as follows (the path "/home/dario" will have to be substituted as well):

    - # RICEDDARIO package [https://github.com/dcorrada/RICEDDARIO]
    - # main paths
    - export PATH=/usr/local/GITs/RICEDDARIO/structure:/usr/local/RICEDDARIO/WORKFLOW:[...]
    - export PERL5LIB=/usr/local:/usr/local/RICEDDARIO:$PERL5LIB
    - # EMMA
    - export PATH=/usr/local/RICEDDARIO/EMMA/EMMA/bin:/usr/local/RICEDDARIO/EMMA/RAGE/bin:$PATH
    - export PERL5LIB=/usr/local/RICEDDARIO/EMMA:$PERL5LIB
    - # ISABEL
    - export PATH=/usr/local/RICEDDARIO/ISABEL/bin:$PATH
    - export PERL5LIB=/usr/local/RICEDDARIO/ISABEL:$PERL5LIB
    - # third parties scripts
    - export PATH=/usr/local/RICEDDARIO/third_parties/PyMol:/usr/local/RICEDDARIO/third_parties/MAQ:[...]
    
    + # RICEDDARIO package [https://github.com/dcorrada/RICEDDARIO]
    + export RICEDDARIOHOME=/usr/local/RICEDDARIO
    + export PERL5LIB=/usr/local:$PERL5LIB
    + source /usr/local/RICEDDARIO/.paths.sh

***

Clone the RICEDDARIO package:

    $ git clone https://github.com/dcorrada/RICEDDARIO.git

Then, launch the installer script to update your bashrc file:

    $ cd RICEDDARIO;
    $ ./INSTALL.pl