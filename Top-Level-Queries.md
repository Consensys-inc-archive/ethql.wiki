### Select a single block
Select a single block by one of the following: `number: int`, `tag: string`, or `hash: string`.
```graphql
{
  block(number: 12345) {
    hash
  }
}
```
### Select multiple blocks
Select multiple blocks by either `numbers: [int]` or `hashes: [string]`.
```graphql
{
  blocks(numbers: [1202, 20502, 292]) {
    hash
  }
}
```
### Select a range of blocks
Select a range of blocks by either `numberRange: [int, int]` or `hashRange: [string, string]`.
```graphql
{
  blocksRange(numberRange: [10, 12]) {
    timestamp
  }
}
```
### Select an account
Select an account by `address: string`.
```graphql
{
  account(address: "0x0000000000000000000000000000000000000000") {
    balance
    code
    transactionCount
  }
}
```
### Select a transaction
Select a transaction by `hash: string`.
```graphql
{
  transaction(hash: "0xdccbeb289f6630fd76fa2681837422fda9f76449653aa750d4e6b2822cf300fd") {
    nonce
  }
}
```
### Check server health
Check if the server is healthy.
```graphql
{
  health
}
```