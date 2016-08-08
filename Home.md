Welcome to the ScheduleBackupLambda Project!

AWS is not providing any option to schedule AMI of EBS snapshot. So we have to run a server for scheduling regular EBS snapshot and AMIs scripts. AWS Lambda gives option to save our function on AWS itself and CloudWatch has an option to schedule the functions. In this project, I am trying to leverage both and achieve a perfect solution for backup using AWS native services with $0 cost !!!

Following are the functions you have to create in Lambda
* AmiBackup
* AmiRetention
* EsbBackup
* SnapshotRetention

You can use following tags for your instances:

_Name		          – Any aws supported name  _
_CreateAmiBackup               - ['y', 'yes', 't', 'true', '1']  _
_AmiBackupDates	          - [1-31]/Daily/[sun-sat]/[Sunday-Saturday]  _
_BackupWindowUTC	          - [0-23]_
_ExcludeDevices (optional)	  - /dev/sd[b-z]  _
_TransferAmi (optional)	  -  Future option_


You can use following tags for your EBS volumes:  

_BackupWindowUTC - [0-23]_
_SnapshotRetentionDays - Any integer_

Schedule AmiBackup and EbsBackup hourly and retention functions weekly.
