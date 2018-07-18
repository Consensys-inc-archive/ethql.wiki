The following parameters can be queried on an account. For details on each parameter, please see below.

```graphql
{
  account(address: "0x0000000000000000000000000000000000000001") {
    address
    balance
    code
    type
    transactionCount
  }
}
```
The example query above returns the following:
```graphql
{
  account(address: "0x0000000000000000000000000000000000000001") {
    address
    balance
    code
    type
    transactionCount
  }
}
```
### `address`
Type: Address

Returns the address of this account.

### `balance(unit)`
Input: `unit: Unit`

Type: Long

Returns the balance of this account.
### `code`
Type: String

Returns the code behind this account.
### `type`
Type: AccountType

Returns the type of this account.
### `transactionCount`
Type: Int

Returns the number of transactions this account has sent.
### `storage`
Type: Storage

Returns the storage of this account.