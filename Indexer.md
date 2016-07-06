The indexer is a core component of the Gophr infrastructure and is located in the main `gophr` repo in `gophr/indexer`.

### Responsibility
It's responsible for aggregating important and popular go packages from the community and storing them in our own internal database. We will go in to more detail about what exactly is going in the component and how it works, but ideally it's job is to make sure that we regularly index all (or the most important) go packages from a source (Github).

### Data sources
We currently only support packages from Github for now, but we collect from a two different places in particular. This first being from Google themselves at `godoc.org/index`. Godoc contains an automatically curated list of go packages from across the community. 