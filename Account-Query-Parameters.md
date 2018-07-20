The following parameters can be queried on a block. For details on each parameter, please see [EthQL demo](https://ethql-alpha.infura.io/graphql).
```graphql
{
 account(address: "0x06012c8cf97BEaD5deAe237070F9587f8E7A266d"){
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
 account(address: "0x06012c8cf97BEaD5deAe237070F9587f8E7A266d"){
    address: "0x06012c8cf97BEaD5deAe237070F9587f8E7A266d"
    balance: 115230519133500390000
    code: "0x6060604052600436106102a55763ffffffff60e060020a60003504166301..."
    type: null
    transactionCount: 1
 }
}
```