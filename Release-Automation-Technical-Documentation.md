# Release Automation Pipeline Documentation

The release automation pipeline consists of two parts  

1. Release script -- organizes the order of the release and invokes each module when needed  
2. Modules -- each module contains the logic and parameters for a specific release step  

## Release Script

The release script to initiate running of the release pipeline can be located on 
reactomerelease.oicr.on.ca:/usr/local/gkbdev/scripts/release

### Release.pl

This script will run the release pipeline steps indicated when given a comma separated list and/or a 
range indicated by “..” between two numbers.  The mapping of numbers to steps will be printed when 
running this script with no arguments.

Depending on the steps chosen, the script will prompt the user for information necessary to run those
steps.

Usage:

- perl release.pl (prints usage instructions)
- perl release.pl 1 (runs the first step in the pipeline)
- perl release.pl 1,2,3 (runs steps one, two, and three in the pipeline)
- perl release.pl 1..5 (runs steps one through five in the pipeline)
- perl release.pl 1..5,7..9 (runs steps one through five followed by steps seven through nine – i.e. 
skip step six)