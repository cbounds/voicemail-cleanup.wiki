Usage:

voicemail-cleanup is run by the command line 'java -jar voicemail-cleanup'

All input data is by environment variables.
There is a Windows .bat file and a Linux shell script in the code tree which provide sample executions.
There are four environment variables.  They are:

TWILIO_ACCOUNT_SID=\<Account SID from the Twilio dashboard\>  
TWILIO_AUTH_TOKEN=\<Auth Token from the Twilio dashboard\>  
TWILIO_LOG=\<log file name\>  
TWILIO_ERR=\<stderr file name\>  

The log and stderr files must be writable by whatever account runs the cleanup job.
Both files operate in append mode, so they must be rolled/cleaned up occasionally.
If there is no log file or it can't be written, an error will be thrown.
If there is no stderr file, the output will be directed to the shell, and then probably lost at the end of the run.

Once the environment variables are set, the command:

`java -jar voicemail-cleanup.jar`

will run the cleanup.
The output to both the shell and the log file is a listing of the recording SIDs, the age of the recording in days,
and if that age is greater than 30, the word DELETING.

I have a Windows scheduled task to run this weekly.
That should be often enough to manage recordings without being so often as to drive churn.

Development notes:

* Security: The Twilio SID and AUTH TOKEN are fed in by environment variables.
These are security sensitive values - they are the keys to the kingdom on Twilio.
If your development tool allows adding environment variables in config files, that's a
powerful convenience, but DO NOT check said files in to the repository.
Security products scan for this and you will get a hand-slap email plus Twilio will
change the AUTH TOKEN.  Within about an hour.
Go ahead - ask me how I know.

    I've also authorized GitGuardian, so spotting checked-in secrets should be even faster now.