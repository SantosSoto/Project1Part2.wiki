# SPECIAL ISSUES
## SPECIAL ISSUE 1
### When the instance is shut down the data is lost. To stop this from occurring we need to export the EC2 instance as a VM into an Amazon S3 bucket. The cost of this would be incredibly inexpensive. For anything less than a single GB it will cost about $0.023 per month that is stored in S3 bucket. Creating the AMI itself is free, the cost only comes from the storage itself. 
The AWS docs are pretty vague about the process itself but from several linked documents I’ve gathered that you need to export your already existing and working EC2 instance (the AMI is already installed on EC2 instance) into a VM using VM import to Citrix Xen, Microsoft Hyper-V, or VMware vSphere. From there you need to create the S3 bucket where you wish to store it, make sure to pick the correct region and configure it correctly using your console or the AWS command line interface (CLI). After that is set up you need to VM export it into your S3 bucket with your S3 key using the AWS CLI. From there if you want to restore the instance you need to VM import from your S3 bucket and it’ll bring the instance back as it was. 
We ran this through ChatGPT to check if our understanding of the issue was correct and it corrected a few parts. Here is what it had to say:


## SPECIAL ISSUE 2


