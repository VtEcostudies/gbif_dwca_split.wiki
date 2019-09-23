I'm writing from memory the process to load gbif-split Data Resources into VAL using biocache.

Initially, I did a complete test on 4 DRs. When that worked, I added the remaining 367 DRs.

However, the success with the first 4 did not translate to the 367. Several things went wrong:

1. My Zip utility didn't work properly to zip large DwCA archives. The asynchronous process loop caused ongoing zip jobs to squash earlier jobs. This created corrupted DwCA files. This wasn't readily obvious because I used biocache load all. I didn't notice that some files didn't load. I fixed the Zip utility by making it synchronous (the loop finishes zipping archive 1 before it starts archive 2.).
2. I re-ran biocache load all, which seemed to succeed. Then I did process-local-node and index-local-node, which reported completing about 4.25M records. However an occurrence search https://biocache-ws.vtatlasoflife.org/occurrences/search?pageSize=0 showed just 155K records.
3. I tried sampling, processing and indexing individual DRs, and a lot more. Nothing worked.

NOTE: AT this point, I asked the ALA group for help: 
- https://atlaslivingaustralia.slack.com/archives/CCTFGEU1G/p1568041064101900
- https://atlaslivingaustralia.slack.com/archives/CCTFGEU1G/p1568041110102700

4. Then I tried again, this time using eg. biocache load dr43 -fl. When I did that, a call to biocache index -dr dr43 had errors - solr fields missing and added on the fly which caused errors. This happened a few times, but each time I re-ran the index it added new fields. Eventually the index succeeded, and the records were added to solr.
5. Based upon that success, I did the same thing with the large DR92, the eBird dataset. This worked as well.
6. Now, however, I wanted to re-add all the rest. How to do that without re-adding DR92? See below.

Records before: 4,121,082

* `cd /srv/vtatlasoflife.org/www/gbif-split`
* `mkdir biocache_skip_load_all`
* `find . -size +400k -exec mv -t biocache_skip_load_all/ {} +`
* `sudo biocache load all -fl`
* `sudo biocache process-local-node`
* `sudo biocache index-local-node`

Records after: 4,121,082

So that didn't work. I wonder if there's something different about index-local-node?