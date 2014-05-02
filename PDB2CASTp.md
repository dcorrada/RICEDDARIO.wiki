This script submits in batch a local list of PDB files to [CASTp](http://sts-fw.bioengr.uic.edu/castp/calculation.php) server.

## 1. At first startup

This script requires the installation of the Perl libraries:
* [Mail::IMAPClient](http://search.cpan.org/~djkernen/Mail-IMAPClient/);
* [MIME::Parser](http://search.cpan.org/dist/MIME-tools/lib/MIME/Parser.pm).

At first start you will be asked to set up the configuration of your mail account, since CASTp jobs will be sent to a specific mail address:

    $ PDB2CASTp.pl
    
    *** PDB2CASTp ***
    
    No e-mail account configured yet, do you want to proceed? [y/N] y
    MAIL ADDRESS...: dario.corrada@gmail.com
    USER NAME......: dario.corrada@gmail.com
    PASSWORD.......: ********
    IMAP SEVER.....: imap.gmail.com
    PORT...........: 993
    
    nothing to do, aborting
    
    *** pTSAC2BDP ***

Don't worry about of the last message, simply you haven't submitted any job yet, you only set the conf file.

## 2. Submit your jobs

Let us suppose that you have a lot of jobs that you want to submit in one shot. First of all, move to the folder containing your pdb files:

    $ cd tmp
    $ ls
    
    protein1.pdb  protein2.pdb  protein3.pdb

In this example I will submit only three files, but you can do the same thing with much more files:

    $ PDB2CASTp.pl submit
    *** PDB2CASTp ***
    
    [2014/05/02 15:05:47] retrieving PDB file list...
    [2014/05/02 15:05:47] submitting </home/korda/tmp/protein3.pdb> to CASTp server... JIDIF64008C
    [2014/05/02 15:05:55] submitting </home/korda/tmp/protein1.pdb> to CASTp server... JIDWI19109L
    [2014/05/02 15:06:12] submitting </home/korda/tmp/protein2.pdb> to CASTp server... JIDNS59444L
    [2014/05/02 15:06:19] request(s) sent at <dario.corrada@gmail.com>
    
    *** pTSAC2BDP ***

The script will search the pdb file in your actual folder, submits them to the CASTp server and returns the jobIDs assigned.

***WARNING:*** you must keep in mind that, even if this script send several requests in few time, the CASTp server itself was not designed to handle POST requests. As a consequence, when you try to submit a huge list of jobs (e.g. hundreds or thousands of files) some job collision may happens. In other words, let us suppose that on the web another user is submitting a job in the meanwhile. Rarely, it could be happen that the same jobID will be assigned both to you and others.

## 3. Retrieve your jobs

Usually you have to wait some minutes in order to the job accomplishment. After this time you can fetch the results:

    $ PDB2CASTp.pl fetch
    
    *** PDB2CASTp ***
    
    [2014/05/02 15:16:21] connecting to <imap.gmail.com:993>
    [2014/05/02 15:16:22] <dario.corrada@gmail.com> authenticated
    [2014/05/02 15:16:23] retrieving job JIDIF64008C...
    [2014/05/02 15:16:24] retrieving job JIDWI19109L...
    [2014/05/02 15:16:25] retrieving job JIDNS59444L...
    [2014/05/02 15:16:25] 3 jobs fetched
    
    *** pTSAC2BDP ***
    
    $ls
    
    JIDIF64008C.tar.gz  JIDWI19109L.tar.gz  msg-21509-2.txt  protein1.pdb  protein3.pdb
    JIDNS59444L.tar.gz  msg-21509-1.txt     msg-21509-3.txt  protein2.pdb

The script download the mail message and attachments related to the jobs submitted and remove them from you webmail.

To view your results you can use the PyMOL plugin [CASTpyMOL](http://sts-fw.bioengr.uic.edu/castp/pymol.php)