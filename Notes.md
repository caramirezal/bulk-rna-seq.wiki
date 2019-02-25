## Quality control check

### MultiQC 

Inside the python environment where MultiQC is installed type the following command:

`multiqc reports/FastQC/ -o reports/`

Where reports/FastQC/ represents the path where the FastQC reports are stored.

**NOTE:** During MultiQC installation using pip: `pip install multiqc` the following message raises "Could not install packages due to an EnvironmentError: [Errno 13] Permission denied:". To solve it, you most set a python environment as described [here](https://github.com/googlesamples/assistant-sdk-python/issues/236).

`source ./env/bin/activate`
`python -m pip install multiqc`

In this [thread](http://seqanswers.com/forums/showthread.php?t=24040), normal levels of percentage duplications in RNA Seq runs are discussed. 

