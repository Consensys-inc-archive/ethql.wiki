The following parameters can be queried on the logs of a transaction. For details on each parameter, please see below.
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
    logs {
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

### `index`
Type: Int

Returns the index of this log in the block's logs array.

### `account`
Type: Account

Returns the account that emitted this log.

### `topics`
Type: [String]

Returns the topics under which this log was published.

### `data`
Type: String

Returns the data within this log statement.

### `block`
Type: Block

Returns the block this log was contained in.

### `transaction`
Type: Transaction

Returns the transaction that emitted this log.

### `decoded`
Type: DecodedLog

Returns the decoded log. This is a best-effort interpretation of the log data.  There may be cases where a log cannot be unambiguously decoded. For example, because some standards share event signatures, a single log may appear to match several different standards.