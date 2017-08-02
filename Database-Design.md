This uses files in a file system.

I obtain a download file, (a clp/postcode file) from doogal. I locate it in ./db and name it as "$(constituency name) postcodes.csv". 

I run make_index (a bash script) which creates an index file, located in .idx  the constituency name is held as the file name, "$(constituency name) idx.txt" . 

The naming standards are important as they are used as part of the query and used to join the .csv i.e. or with the index entry. 

This deals with constituency to postcode relation.