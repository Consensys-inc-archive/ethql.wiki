The following parameters can be queried on a transaction. For details on each parameter, please see below.

```graphql
{
  transaction(hash: "0xdccbeb289f6630fd76fa2681837422fda9f76449653aa750d4e6b2822cf300fd") {
    hash
    nonce
    index
    from {
      address
    }
    to {
      address
    }
    value
    gasPrice
    gas
    inputData
    status
    block {
      hash
    }
    logs {
      account {
        address
      }
      topics
      data
    }
    decoded {
      entity
      standard
      operation
      __typename
    }
  }
}
```
The example query above returns the following:
```graphql
```
### `hash`
Type: Hash

Returns the transaction hash.

### `nonce`
Type: Long

Returns the transaction nonce.

### `index`
Type: Int

Returns the index of the transaction within the block.

### `from`
Type: Account

Returns the sender of this transaction.

### `to`
Type: Account

Returns the recipient of this transaction.

### `value(unit)`
Input: `unit: Unit`

Type: Float

Returns the value of this transaction.

### `gasPrice(unit)`
Input: `unit: Unit`

Type: Float

Returns the price set for each gas unit.

### `gas`
Type: Long

Returns the amount of gas expended in the transaction.

### `inputData`
Type: String

Returns the input data to the transaction.

### `status`
Type: TransactionStatus

Returns the status of the transaction.

### `block`
Type: Block

Returns theblock the transaction is contained in.

### `decoded`
Type: DecodedTransaction

Returns the decoded transaction. This is a best-effort interpretation of the transaction data.  There may be cases where a transaction cannot be unambiguously decoded. For example, because some standards share function signatures, a single transaction may appear to match several different standards.