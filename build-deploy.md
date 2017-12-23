# Building lahontan
The following instructions assume you are in the lahontan project root.

## From Source

Execute the install script provided with lahontan:

    `./lib/autoSetup.sh`

Then if there are no errors, source the new user environment.

    `source ~/.bashrc`

## From Singularity Image

Make sure [Singularity](http://singularity.lbl.gov/install-linux) is installed on your machine and that you have sudo privileges.

Build the image by running:

    `sudo singularity build lahontan.simg Singularity`

After building the lahontan image, you no longer need escalated privileges and can use the image on virtually any machine that has singularity installed!