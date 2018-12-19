How one may go about accessing BLAST databases on the cloud varies depending on
where the data comes from and the environment in which it runs.

|Environment |  Origin: NCBI | Origin: User-provided |
|---|---|---|
|VM/AMI | Pre-configured in `/blast/blastdb` | Build your own using:<br> <ul><li>[makeblastdb4cloud]</li><li>[makeblastdb]</li></ul>Install in `/blast/blastdb_custom` |
|Docker| Obtain via:<br><ul><li>[update_blastdb.pl]</li><li>[[remote-fuser\|Getting-blast-databases#remote-fuser]]</li></ul>Install in `/blast/blastdb_custom` | Same as above cell | 

## NCBI provided BLAST databases
The BLAST databases available in Google Cloud Storage (GCS) can be found [here][gcp-blastdbs].

### VM/AMI
The BLAST databases listed above are pre-configured and available on
`/blast/blastdb`. Any user-provided BLAST databases can be installed in
`/blast/blastdb_custom` for ease of integration with BLAST tools on that
VM/AMI.

### Docker
Please see [data provisioning] in our Docker image documentation.

## End user provided BLAST databases
If you want to BLAST against your own BLAST databases (in any enviroment), 
please build your BLAST databases using either [makeblastdb4cloud] or [makeblastdb],
and make those BLAST databases available in `/blast/blastdb_custom`.


## remote-fuser
The BLAST VM/AMI comes [pre-configured with BLAST databases][gcp-blastdbs]
retrieved by this program. It is configured to download the most recent version of
these BLAST databases at the time of the first search, but these BLAST
databases will not be automatically updated as newer databases become
available.

`remote-fuser` downloads the BLAST database over the network, so the first
BLAST search against a new database will be slow. `remote-fuser` caches the
database on disk and subsequent searches will be faster.

`remote-fuser` is part of the [NCBI SRA Toolkit][sra-toolkit-github].
You can download and install `remote-fuser` following [these instructions][remote-fuser-ftp] or via 
a [Docker container][rmt-fuser-github].

[update_blastdb.pl]: https://github.com/ncbi/docker/blob/master/blast/README.md#install-ncbi-provided-blast-databases
[makeblastdb]: https://www.ncbi.nlm.nih.gov/books/NBK279688/
[makeblastdb4cloud]: https://github.com/ncbi/makeblastdb4cloud
[data provisioning]: https://github.com/ncbi/docker/blob/master/blast/README.md#data-provisioning
[gcp-blastdbs]: https://ncbi.github.io/blast-cloud/blastdb/available-blastdbs-gcp.html
[sra-toolkit-github]: https://github.com/ncbi/sra-tools
[remote-fuser-ftp]: ftp://ftp.ncbi.nlm.nih.gov/blast/executables/remote-fuser/README.txt
[rmt-fuser-github]: https://github.com/ncbi/docker/blob/master/remote-fuser/README.md
