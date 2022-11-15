### Q: The continuum looks decoupled from the nodes that should be used to anchor it. How can I fix it?

A: Some recipes modify the continuum regardless of nodes. If you want to realign the nodes to the current continuum, run `Continuum > Other > Extract nodes` with `Mode: cont`.

### Q: It feels like the system table is not up-to-date (especially after removing lines or adding links). Why?

A: Not all recipes force a refresh of the system table when they are run. This is sometimes convenient, because refreshing takes time. To force a refresh, run `Absorbers > Recreate the models`. 
