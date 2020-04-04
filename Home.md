Welcome to the SynoVideoGPS wiki!

# Ideas for Improvement
* Maintain password in separate file or use other means to not require a password as parameter (insecure API call) 
`mypass=$( echo $1 | php -R 'echo urlencode($argn);')`
* Define Album path (excluding '/volumeN/photo' as parameter to be able to run the script from the task scheduler)
