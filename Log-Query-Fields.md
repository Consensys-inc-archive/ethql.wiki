Logs can be queried on transactions, starting with either the root field 'block' or the root field 'transaction'. For information on each field, search the Document Explorer in the EthQL demo for the 'Log' field. 

The following fields can be queried on transaction logs starting at the block root field. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20block(number%3A%205450945)%20%7B%0A%20%20%20%20transactionAt(index%3A%2019)%20%7B%0A%20%20%20%20%20%20logs%20%7B%0A%20%20%20%20%20%20%20%20index%0A%20%20%20%20%20%20%20%20account%20%7B%0A%20%20%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20topics%0A%20%20%20%20%20%20%20%20data%0A%20%20%20%20%20%20%20%20block%20%7B%0A%20%20%20%20%20%20%20%20%20%20hash%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20transaction%20%7B%0A%20%20%20%20%20%20%20%20%20%20hash%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20decoded%20%7B%0A%20%20%20%20%20%20%20%20%20%20event%0A%20%20%20%20%20%20%20%20%20%20entity%0A%20%20%20%20%20%20%20%20%20%20standard%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)
```graphql
{
  block(number: 5450945) {
    transactionAt(index: 19) {
      logs {
        index
        account {
          address
        }
        topics
        data
        block {
          hash
        }
        transaction {
          hash
        }
        decoded {
          event
          entity
          standard
        }
      }
    }
  }
}
```
The example query above returns the following:

```graphql
{
  block(number: 5450945) {
    transactionAt(index: 19) {
      logs {
        index: 12
        account {
          address: "0xA4eA687A2A7F29cF2dc66B39c68e4411C0D00C49"
        }
        topics: [
          "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
          "0x000000000000000000000000de7a1f96feb9cf24e56f93cf245ed13afed15f50",
          "0x000000000000000000000000729ae077e16366bc8a4d3fe41a742b94d73c4aa1"
        ]
        data: "0x0000000000000000000000000000000000000000000015eabf09c17f81b00000"
        block {
          hash: "0x7265fe158123e5cc8fa433c6c82e377cd62aa4efad94a1f7224770f492ca82ad"
        }
        transaction {
          hash: "0xf2554da480e4cba755c8de4dc3df5cba52af13c56239f2fd7e89fffd953b137b"
        }
        decoded {
          event: "Transfer"
          entity: "token"
          standard: "ERC20"
        }
      }
    }
  }
}
```

The following fields can be queried on transaction logs starting at the transaction root field. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20transaction(hash%3A%20%220x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb%22)%20%7B%0A%20%20%20%20logs%20%7B%0A%20%20%20%20%20%20index%0A%20%20%20%20%20%20account%20%7B%0A%20%20%20%20%20%20%20%20address%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20topics%0A%20%20%20%20%20%20data%0A%20%20%20%20%20%20block%20%7B%0A%09hash%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20transaction%20%7B%0A%09hash%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20decoded%20%7B%0A%20%20%20%20%20%20%20%20event%0A%20%20%20%20%20%20%20%20entity%0A%20%20%20%20%20%20%20%20standard%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
    logs {
      index
      account {
        address
      }
      topics
      data
      block {
	hash
      }
      transaction {
	hash
      }
      decoded {
        event
        entity
        standard
      }
    }
  }
}
```
The example query above returns the following:

```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
      logs: [
        {
          index: 38
          account: {
            address: "0x60bf91ac87fEE5A78c28F7b67701FBCFA79C18EC"
          }
          topics: [
            "0x940c4b3549ef0aaff95807dc27f62d88ca15532d1bf535d7d63800f40395d16c",
            "0x000000000000000000000000baa705866f77af9194a8a91b8104438b20272958",
            "0x000000000000000000000000f477dc44297101ab68e7f05936d8f0810a223878",
            "0x484b4e0000000000000000000000000000000000000000000000000000000000"
          ]
          data: "0x0000000000000000000000000000000000000000000000000000001c3e0a3a88000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000",
          block: {
            hash: "0x7d5a4369273c723454ac137f48a4f142b097aa2779464e6505f1b1c5e37b5382"
          }
          transaction: {
            hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb"
          }
          decoded: null
        },
        {
          account: {
            address: "0x9e6B2B11542f2BC52f3029077acE37E8fD838D7F"
          }
          topics: [
            "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
            "0x000000000000000000000000baa705866f77af9194a8a91b8104438b20272958",
            "0x000000000000000000000000f477dc44297101ab68e7f05936d8f0810a223878"
          ]
          data: "0x0000000000000000000000000000000000000000000000000000001c3e0a3a88"
          block: {
            hash: "0x7d5a4369273c723454ac137f48a4f142b097aa2779464e6505f1b1c5e37b5382"
          }
          transaction: {
            hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb"
          }
          decoded: {
            event: "Transfer",
            entity: "token",
            standard: "ERC20"
          }
        }
      ]
    }
  }
}
```