```graphql
{
  block(number: 1234) {
    number
    hash
    parent
    nonce
    transactionsRoot
    transactionCount
    stateRoot
    receiptsRoot
    miner
    extraData
    gasLimit
    gasUsed
    timestamp
    logsBloom
    mixHash
    difficulty
    totalDifficulty
    ommers
  }
}
```
```graphql
{
  block(number: 1234) {
    number: 1234,
    hash: '0x624d6c50f4edff05693806953b211050ef3e674ed18b1a1a6e64352086006f9e',
    parent: {
      number: 1233
    },
    nonce: '0xcca41431b3aa19ba',
    transactionsRoot: '0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421',
    transactionCount: 0,
    stateRoot: '0x1d30299d2a6b35272df4bc4b8ce2a66a400f769b3086f441d637ca61d25f9c55',
    receiptsRoot: '0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421',
    miner: {
      address: '0x9DFc0377058b7b9EB277421769b56Df1395705f0'
    },
    extraData: '0x476574682f76312e302e302d66633739643332642f6c696e75782f676f312e34',
    gasLimit: 5000,
    gasUsed: 0,
    timestamp: '1438272630',
    logsBloom: '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000'
    mixHash: '0xe81e2bba84ab5924bd484624473329fc3538e5848034e58095914a0b16e40c46'
    difficulty: 31164958655,
    totalDifficulty: 28912979795736,
    ommers: null
  }
}
```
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