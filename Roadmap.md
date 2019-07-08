## First phase

1. implement [new concept](https://github.com/aergoio/aergolite-poc/wiki/Proposal) (state) - with db integrity check - without signatures

   currently under development

   \+ ~ 2 weeks (possibly ready on 22/July)

2. apply signatures, aggregation + verification

   if using ECDSA: 5-10 days

   if using [BLS](https://github.com/aergoio/aergolite-poc/wiki/BLS-signatures): 5 days to 1 month (?? - hard to know)

3. documentation (new plugin API), sample applications, site, videos


At this point AergoLite can be released for testing


## Second phase

4. review code, enhance error checking, tests...

5. apply modified WAL branching with better performance

   this is just a performance enhancement. it is not so important now but when done the db files will be non compatible with previous version

   so maybe it is better to implement it before releasing the production ready version, to avoid updates with db migration later

6. apply singe WAL for 2 db files (atomic update on 2 dbs)

   useful for avoiding db corruption, but can be implemented later (maybe not so important)

7. PITR? (block WAL checkpoint + WAL truncation)

   maybe not needed. it could be useful with Raft but possibly overcomed with the new concept

8. additional features

   later
