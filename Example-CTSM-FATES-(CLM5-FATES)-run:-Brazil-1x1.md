1)

<br>

2) 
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

docker run -t -i --hostname=modex --user clmuser -v ~/data/model_data/cesm_input_datasets:/data -v ~/scratch:/ctsm_output serbinsh/ctsm_containers:ctsm-fates_next_api-fates_sci.1.23.0_api.7.1.0 /ctsm_run_scripts/create_case_ctsmfates_1pt_example_1x1brazil.sh -sy='1999-01-01' -ny=5 -rt=startup -mets=1998 -mete=2002

```