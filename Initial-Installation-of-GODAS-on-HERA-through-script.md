The users of HERA who have access to the `/scratch2/NCEPDEV/marine/marineda/scripts`, can use the `godas_init_install_v1p2.sh` script to install for first time GODAS automatically. 


1. Copy the file locally, e.g. 

` cp /scratch2/NCEPDEV/marine/marineda/scripts/godas_init_install_v1p2.sh ~/ `

2. The user has to populate four variables at the beginning of the script:

`vim ~/godas_init_install_v1p2.sh`

`CLONE_DIR= `

`PROJECT_DIR= `

`WORKFLOW_NAME= `

`BRANCH_NAME= `

Save and close the file.

3. `chmod 700  ~/godas_init_install_v1p2.sh`

4. `~/godas_init_install_v1p2.sh`

5. It will ask for your GitHub credentials.


**Caution, the script should be used only for the initial installation of the system.**

