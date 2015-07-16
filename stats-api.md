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

we could put the code into the audit module.
