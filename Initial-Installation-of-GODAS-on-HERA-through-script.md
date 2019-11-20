The users of HERA who have access to the `/scratch2/NCEPDEV/marine/marineda/scripts`, can use the `godas_init_install_v1p2.sh` script to install for first time GODAS automatically. 

There are two scripts available to automatically setup/run GODAS on HERA: one shellp script and the other one python script.
1. /scratch2/NCEPDEV/marine/marineda/scripts/godas_init_install_v1p2.sh
2. /scratch2/NCEPDEV/marineda/common/test.setup_godas_v1.py
  /scratch2/NCEPDEV/marineda/common/test.setup_godas.yaml

Instructions to run these scripts are as follows:
1. Use of godas_init_install_v1p2.sh
   1-1. Copy the file locally, e.g. 

        ` cp /scratch2/NCEPDEV/marine/marineda/scripts/godas_init_install_v1p2.sh ~/ `

   1-2. The user has to populate four variables at the beginning of the script:

        `vim ~/godas_init_install_v1p2.sh`

        `CLONE_DIR= `

        `PROJECT_DIR= `

        `WORKFLOW_NAME= `

        `BRANCH_NAME= `

        Save and close the file.

   1-3. `chmod 700  ~/godas_init_install_v1p2.sh`

   1-4. `~/godas_init_install_v1p2.sh`

   1-5. It will ask for your GitHub credentials.

    **Caution, the script should be used only for the initial installation of the system.**

2. Use of test.setup_godas_v1.py with test.setup_godas.yaml
   2-1. Copy two files locally on HERA, e.g. 

   ` cp /scratch2/NCEPDEV/marineda/common/test.setup_godas_v1.py ~/ `
   ` cp /scratch2/NCEPDEV/marineda/common/test.setup_godas.yaml ~/ `

   2-2. Edit five variables in test.setup_godas.yaml. 
   In test.setup_godas_v1.py, GODAS system build and project set up options are specified through the yaml file. 
   For an example of test.setup_godas.yaml:
   CLONE_DIR: /scratch2/NCEPDEV/marineda/Jong.Kim/godas_test
   PROJECT_DIR: /scratch2/NCEPDEV/marineda/Jong.Kim/scrub/sandbox
   WORKFLOW_NAME: workflow_test
   BRANCH_NAME: develop
   SKIP_BUILD: True

   2-3. Run test.setup_godas_v1.py
        `python ~/test.setup_godas_v1.py`

   2-4. If new GODAS system build is selected with 'SKIP_BUILD: False' in test.setup_godas.yaml, it will ask for your GitHub credentials.

   2-5. During the run of test.setup_godas_v1.py, rocoto workflow run command will be executed 32 times (max_runs = 16*2 at line number 138: test.setup_godas_v1.py) with rocoto job submitting intervals of 3 or 6 minutes. If user want to change the number of rocoto runs, max_runs can be modified accordingly.

   2-6. After loops of rocotorun/rocotostat runs, exit code values of PROJECT_DIR/WORKFLOW_NAME/*.log files will be checked for status of GODAS experiment runs. Upon successful completion of each job, "exit code 0:0" return value is used for confirmation.


