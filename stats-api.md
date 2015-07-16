## Technical Thoughts

### how should statistics be handled?

* we should have a REST API to display the statistics information including images.
  * to display it on a web page in the web ui
    Return values should be json pure data and encoded images.
  * in the beginnig we should start simple with the stats of last week.
* a script should be called, so that the statistics can be generated in a cron job. 
  The REST API also could return a PDF on demand. Then privacyidea command line could be 
  called in a cronjob ( I think i prefer the later, so you have an audit entry and you know, when stastics were retrieved)

### Where should the statistics code be located?

we could put the code into the audit module or keep the statistics logic separated from the audit code.
I prefer the later.

In the later case, the statistics module would have to fetch all data via the audit lib api like using ``Audit::search_query``. Unfortunately at the moment search_query does only return paged results and not results "for the last week".
So search_query needs to be extended, that a query can return a time frame.

