NOTE: Using Ryan Knox et al "Meteorological and surface data at NGEET sites, converted into formats usable by the land-models driving FATES. Surface datasets are model release dependent, and may have to be re-processed for later versions of the model. " driver data. Not yet publicly available.

NOTE: This is a WIP document

<br>

1) Install the Docker engine: https://www.docker.com/get-started

<br>

2) Pull down the latest version of the basic CTSM Docker container:

<br>

```
docker pull serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0
```

<br>

3) Build a new CTSM-FATES case:

Point to a new location with your custom case script, example: "/Users/sserbin/Data/clm_fates_case_scripts" Point this location on the host to the "/ctsm_run_scripts" location in the container, e.g. 

```
/Users/sserbin/Data/clm_fates_case_scripts:/ctsm_run_scripts
```

<br>

```
docker run -t -i --hostname=modex --user clmuser -v /Users/sserbin/Data/clm_fates_case_scripts:/ctsm_run_scripts -v /Volumes/data/Model_Data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /ctsm_run_scripts/create_case_ctsmfates_1pt_example_PA-SLZ.sh -sy='2008-01-01' -ny=5
```

<br>

4) Run the case:
```
docker run -t -i --hostname=modex --user clmuser -v /Users/sserbin/Data/clm_fates_case_scripts:/ctsm_run_scripts -v /Volumes/data/Model_Data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /bin/sh -c 'cd /ctsm_output/CLM5FATES_1552946279_1x1PASLZ/ && ./case.submit'
```
