# Getting BLAST databases on the cloud

How one may go about accessing BLAST databases on the cloud varies depending on where the data comes from and what specific tools are being used.

|Source/Tool |  NCBI | User-provided |
|---|---|---|
|VM/AMI | Pre-configured in `/blast/blastdb` | Install in `/blast/blastdb_custom`|
|Docker| * Download via [`update_blastdb.pl`][update_blastdb] (now cloud aware!) <br> * Configure remote-fuser | * [makeblastdb4cloud]<br> * [makeblastdb] |

## NCBI provided BLAST databases

NCBI provides BLAST databases in its FTP site and in Google Cloud Storage (GCS). These are available via the 
Please see the output of `update_blastdb.pl --showall pretty --source gcp`


## End user provided BLAST databases

[update_blastdb]: https://www.ncbi.nlm.nih.gov/books/NBK532645/
[makeblastdb]: https://www.ncbi.nlm.nih.gov/books/NBK279688/
[makeblastdb4cloud]: https://github.com/ncbi/makeblastdb4cloud
