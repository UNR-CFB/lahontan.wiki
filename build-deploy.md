# Building the UNRCFB RNA-Seq pipeline
The following instructions assume you are in the RNA-Seq project root.

## Prepare to build
Make a build directory.  This directory will contain all of the applications and automation scripts when the build completes.

`mkdir build`

## Build SAMtools
1. Change to the src/samtools directory.

    `cd src/samtools`

1. Configure samtools.

    `./configure`

1. If there were no configuration errors, build and install samtools.

    `make`  
    `make prefix=../../build/samtools install`

1. Change to the project root directory.

    `cd ../../`

##Build SeqTK
1. Change to the src/seqtk directory.

    `cd src/seqtk`

1. Build SeqTk.

    `make`

1. Install SeqTk.

    `mkdir ../../build/seqtk`  
    `cp seqtk trimadap ../../build/seqtk`

1. Change to the project root directory.

    `cd ../../`

##Copy stranded_classifier to build directory.
1. Change to the src directory.

    `cd src/`

1. Copy the stranded_classifier directory to build.

    `cp -r stranded_classifier ../build`

1. Change to the project root directory.

    `cd ../`

##Copy vendored applications to build directory.
The bin directory contains ready-to-run binaries of pipeline applications.

1. Change to the bin directory.

    `cd bin`

1. Copy binaries to the build directory.

    `cp -r * ../build/`

1. Change to the project root directory.  The RNA-Seq pipeline is now built.

    `cd ../`

##Copy scripts
The scripts directory contains RNA-Seq helper applications.

1. Copy the scripts directory.

    `cp -r scripts/ build/`

##Deployment
The build directory contains the RNA-Seq pipeline.  It can be renamed and moved to your preferred file system location.

Once the build directory is moved to its final location, applications can be added to the user's path to make execution simpler.  The following instructions assume you are in the build directory.

1. Add a RNA-Seq pipeline directory to the user environment.

    ``echo 'export RNASEQDIR='`pwd` >> $HOME/.bashrc``    

1. Add FastQC to the user path.

    `cd FastQC/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

1. Add hisat2 to the user path.

    `cd hisat2/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

1. Add ncbi-blast to the user path.

    `cd ncbi-blast/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

1. Add samtools to the user path.

    `cd samtools/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

1. Add scripts to the user path.

    `cd scripts/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

1. Add seqtk to the user path

    `cd seqtk/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

1. Add stranded_classifier to the user path.

    `cd stranded_classifier`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

1. Add subread to the user path.

    `cd subread/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

1. Source the new user environment.

    `source ~/.bashrc`

Deployment is complete. 