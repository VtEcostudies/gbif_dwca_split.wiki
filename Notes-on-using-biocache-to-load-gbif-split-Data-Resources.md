I'm writing from memory the process to load Data Resources into VAL using biocache.

Initially, I did a test on 4 DRs

find . -size +400k -exec mv -t biocache_skip_load_all/ {} +
