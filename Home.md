# Welcome to the polpc wiki!

Author : Dave Levy  Date : 2 November 2015  Version 1.1

This program tests a post code against a file list of postcodes. It is designed to see if an postcode is within a Parliamentary Constituency. It will take the post code from the command line or as a file. I obtained the reference data from [doogal.co.uk](http://www.doogal.co.uk/ElectoralConstituencies.php). It is currently hard coded to the included reference file, which is Lewisham Deptford. 

The CLI is;

    helpmsg = ' inthisclp.py -q <inputfile> -c <reference file>'

## Futures, maybe

I must develop an elements in constituency report, other improvements would include a return of the count as a response parameter and needs to be part of a suit, the next version needs to output a list of addresses for each  match and maybe there should be a prompt for the reference files.
