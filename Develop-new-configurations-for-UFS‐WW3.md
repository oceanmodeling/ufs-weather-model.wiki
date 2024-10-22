*** 
**WARNING**: THIS PAGE IS CURRENTLY IN ACTIVE DEVELOPMENT. USE THESE INSTRUCTIONS WITH CAUTION AT THIS TIME. CHECK BACK IN FOR A FINALIZED VERSION. 

***

An efficient way to build and run the UFS Weather Model is to use the regression test (`rt.sh`).

It does not require a workflow, pre- or post-processing steps.

The batch submission script is generated.

Any required input data is already available for machines used by the regression test.

Once the rt.sh test completes, you will have a working copy in your run directory where you can make modifications to the namelist and other files, and then re-run the executable.

The steps are:

Clone the source code, then go into the tests directory:

`cd ufs-weather-model (or the top level where you checked out the code)`
`cd tests`

![image](https://github.com/user-attachments/assets/19a84d22-4099-4db3-b8dc-2794960593a1)


Modify the rt.sh script to put the output in a run directory where you have write permission:


Run the rt.sh script from the tests directory:

When the build and run are complete, modify the namelist or model_configure files and re-run by submitting the job_card file:

`cd ufs-weather-model/tests`
`./compile.sh "hercules" "-DAPP=CSTLW -DPDLIB=ON" coastal intel 0 0`
![image](https://github.com/user-attachments/assets/2609cf8b-c458-45d7-95fc-bd60bd1b2066)

/work2/noaa/nos-surge/yunfangs/demo/stmp/yunfangs/FV3_RT/rt_3074887/coastal_ike_shinnecock_ww3_intel
![image](https://github.com/user-attachments/assets/7069be69-d1c6-4d14-9b3a-6e8d06c88e48)

![image](https://github.com/user-attachments/assets/8908e516-d93a-4b6a-ba38-c2ed232f03e5)

![image](https://github.com/user-attachments/assets/4b33a4b8-5ce4-47c5-8353-c4d112867a5c)
![image](https://github.com/user-attachments/assets/ea41560f-94ae-43b3-a3c9-05f9c7fbd75f)

![image](https://github.com/user-attachments/assets/cc40654e-5f90-4144-8e8b-ba9b2f95a475)
