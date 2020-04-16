Welcome to the RestorePurges wiki!

RestorePurges is a utility that will restore Calendar items that have been deleted and possibly purged back to the Calendar.
It creates a list of items in Calendar, and then checks Purges, Recoverable Items, and Deleted Items folders for Calendar items placed there less than 24 hours ago (default), or greater than the date supplied in a command line switch. This date is used to get only items whose Last Modified Date property falls between that date up to today. Then it will move those items from those folders back to Calendar if they do not already exist in Calendar.

You can use this against your mailbox (default) or against another mailbox (command line switch -M) if you have setup Exchange Impersonation.

`=============`  
`RestorePurges`  
`=============`  
`Restores Calendar Items that have been deleted and possibly purged.`  

`Usage:`  
`RestorePurges [-M <SMTP Address>] [-S <Date M/D/Y>] [-?]`  

`-M   [Mailbox - will connect to the mailbox and perform the restore.]`  
`-S   [Date - will use the date as a start point for searching for specific Calendar items.]`  
`-?   [Shows this usage information.]`  

