## Problem

Storing all the blocks of a blockchain on IoT devices may not be feasible due to restricted resources

Not only because of the space required to store all the block headers, but also due to the processing time required to check the entire history of the blockchain


## Proposed idea

A new method of securing a distributed replicated database between many nodes (after reaching consensus)


## Reasoning

On blockchains that use proof-of-work the immutability of the blockchain is reached due to the high difficulty of the task for each block mining. It is almost impossible to revert blocks or build a longer chain unless if controlling more than half of the computing power.

On systems that use another consensus protocol, like proof-of-stake, the chaining appears to not bring immutability. The security of the database state is guaranteed by the last block that reached absolute finality (with enough signatures from the verifiers).

The above statement is confirmed by the discarding of older blocks implemented on Hyperledger and in a more radical way by the use of only a single zero-knowledge proof on the Coda protocol to secure the database state (no chain of blocks).


## Proposal

Implement a method for securing a replicated database using just a single "block", or `state agreement`.

But unlike Coda, using `BLS signature aggregation` to minimize the size of the signatures (for now) and maybe later move to STARKs when the quantum computers start to become a threat and we have stable implementations of STARKs, probably with smaller footprint.

The proposed method also allows to have some nodes in the network that keep the full history of transactions and the whole blockchain. This is required on many use cases for auditing and debugging.


## How

In a normal blockchain each block stores information that makes the database move from state A to state B.

In the proposed method each "block" would also contain a representation of the `final state` of the database, after the transactions from that block are applied. This representation is made via a hash.

To avoid hashing the entire database at once, each db page has its own hash. And the final hash is calculated by:

```
hash = sha256(page1_hash | page2_hash | page3_hash | ...)
```

The hashes for each db page are kept on memory on an array that uses the page number as the index.

```
hash = page_hashes[page_number-1];
```

In this way when the library is loading the database it can verify only the pages that are being loaded, without the need to verify the entire database.


## Security

When loading the database, the engine follows these steps:

1. Load all the page hashes from the metadata database to the array
2. Calculate the db state hash using the above array
3. Check if the state hash equals the one stored on the stored db state agreement (last block)
4. Verify if the state agreement is valid by checking the signatures

If an attacker modifies a page on the main db, the hash of that page also changes and so the final state hash.

He/She would need to create another state agreement (block) with enough signatures. The public keys are stored on the main database and changing them also changes the pages and the final state hash.

Notice that if the attacker is able to do this, it would also be able to rewrite the entire blockchain.

(correct me if I am wrong)


## Notes

Consider that in AergoLite if there are no new transactions being generated, there are no new blocks being generated too (minimal network resource consumption).

So AergoLite would have 3 modes of operation related to data pruning (excluding #3):

1. Keep all the blocks and transactions
2. Keep all the blocks but discard old transactions (basic pruning)
3. _[this idea is patented :( ]_ Also discard old blocks (advanced pruning)
4. No blockchain at all! Just the last "block" (or agreement) is kept (and some nodes can keep the history for auditing reasons)
