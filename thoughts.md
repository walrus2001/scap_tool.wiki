The program should take in a 'check' file (json format) which is basically a list of commands to run and a expected output from the commands. The output of the program should be a ckl but also be able to output XCCDF and json (because I like json). 

Focusing on Linux right now

Fix commands:
identify restart required output? Maybe part of the input?

Check file context:
identify the file and the 

ScapScan (by Stig)
-contains data from checkFile
-handles running the scan
-produces scapResults object (per stig)

ScapResults (by stig) - struct?
-contains the results of the ScapScan

CheckInput (by input file)
-data from input files
-creates ScapScan objects

resultsOutput (by stig)
-takes ScapResults object and outputs into different formats
-ckl, json, xccdf

DebugLog
-contains the debug data
-outputs to terminal or file - json or txt?

connect over ssh to save results
send post to http service with results
