Usage:

voicemail-cleanup is run by the command line 'java -jar voicemail-cleanup'

All input data is by environment variables.
There is a Windows .bat file and a Linux shell script in the code tree which provide sample executions.
The environment variables are:

Development notes:

* Security: The Twilio SID and AUTH TOKEN are fed in by environment variables.
These are security sensitive values - they are the keys to the kingdom on Twilio.
If your development tool allows adding environment variables in config files it's a
powerful convenience, but DO NOT check them in to the repository.
Security products scan for this and you will get a hand-slap email plus Twilio will
change the AUTH TOKEN.  Within about an hour.
Go ahead - ask me how I know.

    I've also authorized GitGuardian, so spotting checked-in secrets should be even faster now.