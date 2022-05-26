**Written by Shannon Osborne on 05/26/2022**

### MAGIC owner responsibilities
- Update the code
- Update the central store files
- Pull any changes to SOGS machine
- Communicate to the FGS team members when they need to update their local code and files


### Location of data files that used to be in the repository and are not on central store
- `jwst_magic/data/templates` permanently exist in `/itar/jwst/tel/share/wf_guiding/magic_data_files/`
- `jwst_magic/data/readnoise.yaml` permanently exists in `/itar/jwst/tel/share/wf_guiding/magic_data_files/`
- The DHAS section of the MAGIC user guide has been moved to: `/itar/jwst/tel/share/wf_guiding/magic_user_guide/v_testing_in_dhas.md`
- Other data files that were no longer used by MAGIC now live in `/itar/jwst/tel/share/wf_guiding/magic_data_files/` as well


### MAGIC on the SOGS machine
- MAGIC must be installed on SOGS through the grit repository (link below) which is mirrored from this GitHub repository. So any changes made to this GitHub repo will be automatically pulled into the grit repository, which can then be pulled on to SOGS (this process is because SOGS cannot access the internet).
- Grit Repository: https://grit.stsci.edu/JWST-FGS/jwst-magic
- SOGS must have the environment variable `MAGIC_OUT_PATH` set for the path where the data will be saved


### How to run the SOGS naming tests on a local machine
- You can run tests that were build to test the SOGS naming structure of the GUI. You will need to run pytest 2x, once with these code changes and once without in order to cover running all the tests.
- To set up the SOGS testing on your local machine:
  - Make a folder that will act as your local path structure
  - You will add the following lines to the following files (consider stashing these changes on git so they can be easily pulled into a branch)
      - In mainGUI.py:
          - Add `SOGS_PATH = 'path/to/your/fake/sogs/folder'` under `MAGIC_OUT_PATH = os.environ.get('MAGIC_OUT_PATH') # Location only for Commissioning Naming`
          - Replace `if not utils.on_sogs_network():` with `if utils.on_sogs_network():`
      - In test_background_stars.py:
          - Add `SOGS = True` underneath `SOGS = utils.on_sogs_network()`
      - In test_main_gui.py:
          - Add `SOGS = True` underneath `SOGS = utils.on_sogs_network()`
      - In test_segment_guiding.py:
          - Add `SOGS = True` underneath `SOGS = utils.on_sogs_network()`

