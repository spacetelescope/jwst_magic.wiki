**Written by Shannon Osborne on 05/26/2022**

Note that this information expands on the basic installation notes from the README.md file in this repository with specific information on downloading the files. But the installation notes in the README should still be folllowed (e.g. confirming that the jwst-fgs-countrate tool must be installed).

### Information on how to install the repository with all it's relevant data
- Make a new conda environment if you want (see README)
- Install jwst-fgs-counrate tool if it's not already installed (see README)
- In a terminal where you want your magic repository to be, type:
  - `$ git clone git@github.com:spacetelescope/jwst_magic.git`
  - Once the clone is complete, you will need to re-install the package by typing:
  - `$ cd jwst_magic`
  - `$ conda activate <name_of_your_magic_environment>`
  - `$ pip install -e .`
- Now you need to get the files that we removed from the repository since you still need these files in order to run MAGIC as you have in the past. These will be all stored within the `jwst_magic` directory but are not tracked by the repository (if you don’t know what that means, that’s okay, MAGIC will take care of all of this for you).
- To grab the `templates/` and the `readnoise.yaml` files, you will need to copy them from central store. Without the templates you cannot write out any .prc files. Without the `readnoise.yaml` file, all read noise values will be set zero, but files will be written out. To grab the files, from the jwst_magic directory that you are in:
    - `$ cp -r /itar/jwst/tel/share/wf_guiding/magic_data_files/templates jwst_magic/data/`
    - `$ cp /itar/jwst/tel/share/wf_guiding/magic_data_files/readnoise.yaml jwst_magic/data/`
- To get the DQ arrays and bias files, MAGIC will now check every time it is imported to see if you have those files, and if you do, that they are the latest version. If you don’t have the files, or they aren’t the latest version, MAGIC will grab the latest files from the CRDS and turn them into the format that MAGIC expects. This is all done behind the scenes, but it might take a while if you don’t already have a CRDS cache on your local machine. To make sure this works correctly on your machine, please do the following in the terminal:
    - `$ ipython`
    - `In [1]: import jwst_magic`
- You should see printout to the terminal that it is grabbing four FGS files and 10 NIRCam files from CRDS. If you see the printout “Warning: Cannot check for newest reference files.”, this could be for one of the following reasons:
    - You may not be connected to the internet
    - You may have a problem with your CRDS cache, in which case:
- If you want to reset your CRDS cache
    - Delete your CRDS cache directory (in your `/home` directory)
    - Re-import MAGIC in a new `IPython` session (which will re-download your cache)