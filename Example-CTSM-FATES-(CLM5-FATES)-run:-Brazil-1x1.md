**Option 1: Run the Jupyter notebook**
https://github.com/serbinsh/ctsm_containers/blob/master/notebooks/ctsm_fates/ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0_brazil_1x1.ipynb {WIP}

<br>
<br>

**Option 2: Run in the basic bash terminal**
<br>

1) Install the Docker engine: https://www.docker.com/get-started

<br>

2) Pull down the latest version of the basic CTSM Docker container 

<br>

```
docker pull serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0
```

<br>

3) Build a new CTSM-FATES case:

```
Data directory in container: /data
Output directory in container: /ctsm_output
Use the -v flag to remap to local locations
```

```
Use these arguments to setup the case:
[optional] Case root location on the container. Defaults to /ctsm_outputs which you can redirect to any location of interest on the host with the -v flag
-cr|--case_root=/ctsm_outputs
start_year: integer start date for the case. NOTE: need to enter with single quotes
-sy|--start_year=’1999-01-01’
num_years: number of years to run the model
-ny|--num_years=5
Select run type
-rt|--run_type=startup
Select met range to use by selecting the start year
-mets|--met_start=1998
 And end year of the met files.  Met will be appropriately “recycled” if run length is longer than met length
-mete--met_end=2002
```

<br>

```
docker run -t -i --hostname=modex --user clmuser -v /Volumes/data/Model_Data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /ctsm_run_scripts/create_case_ctsmfates_1pt_example_1x1brazil.sh -sy='1999-01-01' -ny=5 -rt=startup -mets=1998 -mete=2002
```

```
130-199-9-234:~ sserbin$ docker run -t -i --hostname=modex --user clmuser -v ~/data/model_data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /ctsm_run_scripts/create_case_ctsmfates_1pt_example_1x1brazil.sh -sy='1999-01-01' -ny=5 -rt=startup -mets=1998 -mete=2002
/ctsm_run_scripts
CASEROOT location = /ctsm_output
Model simulation start year  = 1999-01-01
Number of simulation years  = 5
Run type = startup
DATM_CLMNCEP_YR_START: 1998
DATM_CLMNCEP_YR_END: 2002
*** start: 1552925946
*** Building CASE: /ctsm_output/CLM5FATES_1552925946_1x1brazil
Running with CTSM location: /ctsm
Compset longname is 2000_DATM%GSWP3v1_CLM50%FATES_SICE_SOCN_MOSART_SGLC_SWAV
Compset specification file is /ctsm/cime_config/config_compsets.xml
Compset forcing is 1972-2004
ATM component is  Data driven ATM  GSWP3v1 data set
LND component is clm5.0:FATES (Functionally Assembled Terrestrial Ecosystem Simulator) Ecosystem Demography model: (experimental)
ICE component is Stub ice component
OCN component is Stub ocn component
ROF component is MOSART: MOdel for Scale Adaptive River Transport
GLC component is Stub glacier (land ice) component
WAV component is Stub wave component
ESP component is
Pes     specification file is /ctsm/cime_config/config_pes.xml
Machine is modex
Pes setting: grid match    is l%1x1|l%CLM_USRDAT
Pes setting: grid          is a%1x1_brazil_l%1x1_brazil_oi%null_r%null_g%null_w%null_m%null
Pes setting: compset       is 2000_DATM%GSWP3v1_CLM50%FATES_SICE_SOCN_MOSART_SGLC_SWAV
Pes setting: tasks       is {'NTASKS_ATM': 1, 'NTASKS_ICE': 1, 'NTASKS_CPL': 1, 'NTASKS_LND': 1, 'NTASKS_WAV': 1, 'NTASKS_ROF': 1, 'NTASKS_OCN': 1, 'NTASKS_GLC': 1}
Pes setting: threads     is {'NTHRDS_ICE': 1, 'NTHRDS_ATM': 1, 'NTHRDS_ROF': 1, 'NTHRDS_LND': 1, 'NTHRDS_WAV': 1, 'NTHRDS_OCN': 1, 'NTHRDS_CPL': 1, 'NTHRDS_GLC': 1}
Pes setting: rootpe      is {'ROOTPE_OCN': 0, 'ROOTPE_LND': 0, 'ROOTPE_ATM': 0, 'ROOTPE_ICE': 0, 'ROOTPE_WAV': 0, 'ROOTPE_CPL': 0, 'ROOTPE_ROF': 0, 'ROOTPE_GLC': 0}
Pes setting: pstrid      is {}
Pes other settings: {}
Pes comments: none
 Compset is: 2000_DATM%GSWP3v1_CLM50%FATES_SICE_SOCN_MOSART_SGLC_SWAV
 Grid is: a%1x1_brazil_l%1x1_brazil_oi%null_r%null_g%null_w%null_m%null
 Components in compset are: ['datm', 'clm', 'sice', 'socn', 'mosart', 'sglc', 'swav', 'sesp', 'drv', 'dart']
No project info available
No charge_account info available, using value from PROJECT
cesm model version found: clm5.0.dev008-88-ge862304
Batch_system_type is none
 Creating Case directory /ctsm_output/CLM5FATES_1552925946_1x1brazil
*** Switching directory to CASE: /ctsm_output/CLM5FATES_1552925946_1x1brazil

...

sice built in 1.847934 seconds
sesp built in 1.902312 seconds
socn built in 2.048239 seconds
sglc built in 2.171624 seconds
swav built in 2.178376 seconds
datm built in 3.448157 seconds
mosart built in 9.395214 seconds
Building cesm with output to /ctsm_output/CLM5FATES_1552925946_1x1brazil/bld/cesm.bldlog.190318-161928
Time spent not building: 3.344911 sec
Time spent building: 184.835321 sec
MODEL BUILD HAS FINISHED SUCCESSFULLY
*** Finished building new case in CASE: /ctsm_output/CLM5FATES_1552925946_1x1brazil
```

<br>

4) Run the case:
```
docker run -t -i --hostname=modex --user clmuser -v /Volumes/data/Model_Data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /bin/sh -c 'cd /ctsm_output/CLM5FATES_1552925946_1x1brazil/ && ./case.submit'
```

<br>

```
...
Finished creating component namelists
-------------------------------------------------------------------------
 - Prestage required restarts into /ctsm_output/CLM5FATES_1552925946_1x1brazil/run
 - Case input data directory (DIN_LOC_ROOT) is /data/
 - Checking for required input datasets in DIN_LOC_ROOT
-------------------------------------------------------------------------
run command is mpirun -np 1 -npernode 4 /ctsm_output/CLM5FATES_1552925946_1x1brazil/bld/cesm.exe  >> cesm.log.$LID 2>&1
```

<br>

5) Explore the outputs in "~/scratch/CLM5FATES_1552925946_1x1brazil/run"

```
130-199-9-234:run sserbin$ ncrcat CLM5FATES_1552925946_1x1brazil.clm2.h0.* all_years.nc

130-199-9-234:run sserbin$ ncview all_years.nc
```