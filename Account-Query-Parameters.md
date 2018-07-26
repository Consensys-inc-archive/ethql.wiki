The following parameters can be queried on an account. For information on each field, search the Document Explorer in the EthQL demo for the 'Account' field. [Fiddle with this query.](http://ethql-lb-979715030.eu-west-3.elb.amazonaws.com/graphql?query=%7B%0A%20account(address%3A%20%220x06012c8cf97BEaD5deAe237070F9587f8E7A266d%22)%7B%0A%20%20%20%20address%0A%20%20%20%20balance%0A%20%20%20%20code%0A%20%20%20%20type%0A%20%20%20%20transactionCount%0A%20%7D%0A%7D)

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