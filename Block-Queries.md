### `number` 
Type: BlockNumber

Returns the block number.

### `hash`
Type: Hash

Returns the block hash.

### `parent`
Type: Block

Returns the parent block.

### `nonce`
Type: String

Returns the block nonce.

### `transactionsRoot`
Type: Bytes32

Returns the block's transactions trie root.

### `transactionCount`
Type: Int

Returns the number of transactions in the block.

### `stateRoot`
Type: Hash

Returns the block's state trie root.

### `receiptsRoot`
Type: Hash

Returns the receipt trie root.

### `miner`
Type: Account

Returns the miner's account.

### `extraData`
Type: String

Returns any extra data attached to the block.

### `gasLimit`
Type: Long

Returns the cumulative gas limit of all transactions in this block.

### `gasUsed`
Type: Long

Returns the cumulative gas used of all transactions in this block.

### `timestamp`
Type: String

Returns the timestamp when block was mined, in seconds after epoch.

### `logsBloom`
Type: String

Returns the bloom filter for the logs contained in this block.

### `mixHash`
Type: Hash

Returns the mix hash for this block.

### `difficulty`
Type: Long

Returns the difficulty of this block.

### `totalDifficulty`
Type: Long

Returns the total difficulty of the canonical chain this block is part of.

### `ommers`
Type: [Block]

Returns the ommer blocks (also known as 'uncles').

### `transactionAt(index)`
Input: `index: Int`

Type: Transaction

Gets a single transaction from this block, addressed by its position in the block.

### `transactions(filter)`
Input: `filter: TransactionFilter`

Gets all transactions from this block. If a filter is passed, only the transactions matching the filter will be returned.

### `transactionsInvolving(participants, filter)`
Inputs: `participants: [Address]!`, `filter: TransactionFilter`

Type: [Transaction]

Gets all transactions from this block as long as they involve any of the addresses specified. If a filter is passed, only the transactions matching the filter will be returned.

### `transactionsRoles(from, to, filter)`
Inputs: `from: Address`, `to: Address`, `filter: TransactionFilter`

Type: [Transaction]

Gets all transactions from this block where the provided addresses take the indicated roles. If a filter is passed, only the transactions matching the filter will be returned.