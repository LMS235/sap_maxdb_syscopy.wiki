# Welcome to the sap_maxdb_syscopy wiki!

With this script, a MaxDB system copy via pipe can be carried out completely automatically.
Use at your own risk. No warranty or support!

Download to Unix / Linux Server (tested on AIX 7.1, SLES 11, SLES 12 and SLES 15) and run `sap_maxdb_syscopy.sh` as `<sid>adm`.

- Automatic checks at the beginning

![Automatic System Checks](http://www.florian-lamml.de/images/syscopy_pre_checks.png)

- Summary with different DB versions

![Summary with different DB version](http://www.florian-lamml.de/images/syscopy_summary_dbdiff.png)

- Summary with stopped target database

![Summary with offline target DB](http://www.florian-lamml.de/images/syscopy_summary_dboffline.png)

- Information at the end (in logfile)

![Finish in Logfile](http://www.florian-lamml.de/images/syscopy_summary_finishlog.png)
