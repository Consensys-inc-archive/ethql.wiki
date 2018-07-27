Use Cases
* [Information on a single block](#Information-on-a-single-block)
* [Information on specific blocks](#Information-on-specific-blocks)
* [Information on a range of blocks](#Information-on-a-range-of-blocks)
* [Information on an account](#Information-on-an-account)
* [Information on a transaction](#Information-on-a-transaction)

## Information on a single block
Fetch all transactions from block 5000000 that have input data, and for those that can be decoded as token transfers, return the token symbol, sending and receiving addresses, as well as the token balance of the sending address. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20block(number%3A%205000000)%20%7B%0A%20%20%20%20hash%0A%20%20%20%20transactions(filter%3A%20%7B%20withInput%3A%20true%20%7D)%20%7B%0A%20%20%20%20%20%20index%0A%20%20%20%20%20%20hash%0A%20%20%20%20%20%20from%20%7B%0A%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20to%20%7B%0A%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20decoded%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20ERC20Transfer%20%7B%0A%20%20%20%20%20%20%20%20%20%20tokenContract%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20symbol%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20from%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20account%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%09address%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20tokenBalance%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20to%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20account%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)
```graphql
{
  block(number: 5000000) {
    hash
    transactions(filter: { withInput: true }) {
      index
      hash
      from {
        address
      }
      to {
        address
      }
      decoded {
        ... on ERC20Transfer {
          tokenContract {
            symbol
          }
          from {
            account {
                address
            }
            tokenBalance
          }
          to {
            account {
              address
            }
          }
          value
        }
      }
    }
  }
}
```
## Information on specific blocks
Get the amount of gas expended in each transaction sent from address "0xF5bd64885c1330994Ca1E51c003916F3278A8bE9" in blocks 5942631, 5942640, 5927788, and 5441440. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20blocks(numbers%3A%20%5B5942631%2C%205942640%2C%205927788%2C%205441440%5D)%20%7B%0A%20%20%20%20transactionsRoles(from%3A%220xF5bd64885c1330994Ca1E51c003916F3278A8bE9%22)%20%7B%0A%20%20%20%20%20%20gasPrice%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)
```graphql
{
  blocks(numbers: [5942631, 5942640, 5927788, 5441440]) {
    transactionsRoles(from:"0xF5bd64885c1330994Ca1E51c003916F3278A8bE9") {
      gasPrice
    }
  }
}
```
## Information on a range of blocks
For all blocks between 5400000 and 5400005 inclusive (6 blocks), get the balance of all addresses that sent a transaction. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20blocksRange(numberRange%3A%20%5B5400000%2C%205400005%5D)%20%7B%0A%20%20%20%20transactions%20%7B%0A%20%20%20%20%20%20hash%0A%20%20%20%20%20%20value%0A%20%20%20%20%20%20from%20%7B%0A%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%20%20balance%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20to%20%7B%0A%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)
```graphql
{
  blocksRange(numberRange: [5400000, 5400005]) {
    transactions {
      hash
      value
      from {
        address
        balance
      }
      to {
        address
      }
    }
  }
}
```
## Information on an account
Reveal what is stored at Solidity Contract storage at index 0 for account "0x06012c8cf97BEaD5deAe237070F9587f8E7A266d". [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20account(address%3A%20%220x06012c8cf97BEaD5deAe237070F9587f8E7A266d%22)%20%7B%0A%20%20%20storage%7B%0A%20%20%20%20%20value(at%3A%200)%0A%20%20%20%7D%0A%20%7D%0A%7D)
```graphql
{
 account(address: "0x06012c8cf97BEaD5deAe237070F9587f8E7A266d"){
   storage{
     value(at: 0)
   }
 }
}
```
## Information on a transaction
Fetch the log topics and attempt to decode the transaction to reveal event, entity, and standard information of transaction hash "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb". [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20transaction(hash%3A%20%220x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb%22)%20%7B%0A%20%20%20%20logs%20%7B%0A%20%20%20%20%20%20topics%0A%20%20%20%20%20%20decoded%20%7B%0A%20%20%20%20%20%20%20%20event%0A%20%20%20%20%20%20%20%20entity%0A%20%20%20%20%20%20%20%20standard%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
    logs {
      topics
      decoded {
        event
        entity
        standard
      }
    }
  }
}
```