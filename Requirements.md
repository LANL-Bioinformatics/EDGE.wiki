Before adding pipelines/tools into the EDGE framework, it is important that one understands its basic code structure. Here, I will describe only the parts of the EDGE source code that is important for adding a pipeline. For adding a pipeline there are four files or folders that are important. 
	1. thirdParty/
		This folder contains all the third party tools that are used in several of EDGE pipelines. The source code and binaries of the pipeline will reside within this folder.
	2. runPipeline
		This is a perl script that runs the pipeline based on the input it receives from a file in the format of `config_template.txt`. Essentially, the script reads `config_template.txt` type file and determines what tools or pipelines to run.
	3. config_template.txt
		This text file contains information on available pipelines and all the options that are required to run that pipeline.
	4. testData/
		This folder contains test data and a test script associated with each of the available pipeline. 	
