# Terminology
* prefix - What the user has typed so far.
* completions - All possible ways a given prefix can be completed in order to form a valid word or phrase.
* suggestions - The top ranked completions, which will be presented to the user.
* score - An integer representing the popularity of a given completion.
* selection - The suggestion that the user chooses or a new completion that the user submits.

# Goals:
* Fast read
* Relevant to the user.

# Data structures & algorithms
* N nodes
* L prefix length, < 20
* K completions < 30
## Hashtable
* Search:  O(NL) + O(K log K) (sort)
* Space: N
* Bottleneck: O(N)
## Trie
* Search:   O(L) + O(N) + O(K log K)
* Bottleneck: O(N)
![](https://prefixy.github.io/assets/trie-completions-search.png)
* Search: O(L) + O(M) + O(K log K),
* Limit prefix length: 20
Search:   O(1) + O(N) + O(1)
* Limit K < 50
## Prefix Hash Tree
![](https://prefixy.github.io/assets/prefix-hash-tree.png)
we map every node of the trie to a key in a hash. The hash takes up more space than the trie. This is because we lose the trie’s ability to share common characters of prefixes. 
Also need space for load factor
## Comparison
![](https://prefixy.github.io/assets/big-o-summary.png)

# Redis
* In-memory
* Built-in data structure for prefix hash tree
## List
Search: O(1)
Update: O(K), 2 round trips
## Sorted Set
Search: O(log K) 
Update: O(log K)
Advantage: fewer round trips to Redis, less chance of concurrency issues, smaller payloads, a uniqueness guarantee, and non-blocking updates. Sorting is in database level rather then in application level
* Add the new completion with the removed completion’s score plus 1.
![](https://prefixy.github.io/assets/bucket-limit.png)
Give weight to fresh queries over stale queries.
# Persistence
* Enable LRU in Redis to keep only popular data.
* MongoDB

# Future Plan
Find Mongodb disk spack and Redis memory usage ratio to reduce cache miss.