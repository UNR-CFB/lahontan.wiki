# Building the UNRCFB RNA-Seq pipeline
The following instructions assume you are in the RNA-Seq project root.

## Prepare to build
Make a build directory.  This directory will contain all of the applications and automation scripts when the build completes.

`mkdir build`

## Build samtools
1. Change to the src/samtools directory.

    `cd src/samtools`

2. Configure samtools.

    `./configure`

3. If there were no configuration errors, build and install samtools.

    `make`
    `make prefix=../../build/samtools install`

4. Change to the project root directory.

    `cd ../../`

##Build SeqTK
1. Change to the src/seqtk directory.

    `cd src/seqtk`

2. Build SeqTk.

    `make`

3. Install SeqTk.

    `mkdir ../../build/seqtk`
    `cp seqtk trimadap ../../build/seqtk`

4. Change to the project root directory.

    `cd ../../`

##Copy vendored applications to build directory.
The bin directory contains ready-to-run binaries of pipeline applications.

1. Change to the bin directory.

    `cd bin`

2. Copy binaries to the build directory.

    `cp -r * ../build/`

3. Change to the project root directory.  The RNA-Seq pipeline is now built.

    `cd ../`

##Deployment
The build directory contains the RNA-Seq pipeline.  It can be renamed and moved to your preferred file system location.

Once the build directory is moved to its final location, applications can be added to the user's path to make execution simpler.  The following instructions assume you are in the build directory.

1. Add hisat2 to the user path.

    `cd hisat2/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../`

2. Add ncbi-blast to the user path.

    `cd ncbi-blast/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

3. Add samtools to the user path.

    `cd samtools/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

4. Add subread to the user path.

    `cd subread/bin/`  
    ``echo 'export PATH=$PATH:'`pwd` >> $HOME/.bashrc``  
    `cd ../../`

Deployment is complete. 