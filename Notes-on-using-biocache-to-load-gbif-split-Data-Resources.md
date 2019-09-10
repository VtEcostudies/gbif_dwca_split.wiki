I'm writing from memory the process to load Data Resources into VAL using biocache.

Initially, I did a complete test on 4 DRs. When that worked, I added the remaining 367 DRs.

However, the success with the first 4 did not translate to the 367. Several things went wrong:

1. My Zip utility didn't work properly to zip large DwCA archives. The asynchronous process loop caused ongoing zip jobs to squash earlier jobs. This created corrupted DwCA files. This wasn't readily obvious because I used biocache load all. I didn't notice that some files didn't load. I fixed the Zip utility by making it synchronous (the loop finishes zipping archive 1 before it starts archive 2.).
2. I re-ran biocache load all, which seemed to succeed. Then I processed all and indexed all, which reported completing about 4.25M records. An occurrence search https://biocache-ws.vtatlasoflife.org/occurrences/search?pageSize=0 showed just 155K records.
3.

> cd /srv/vtatlasoflife.org/www/gbif-split
> mkdir biocache_skip_load_all
> find . -size +400k -exec mv -t biocache_skip_load_all/ {} +
> sudo biocache load all -fl
> sudo biocache process-local-node
> sudo biocache index-local-node




