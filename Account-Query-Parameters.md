The following parameters can be queried on a block. For details on each parameter, please see [EthQL demo](https://ethql-alpha.infura.io/graphql).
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
```