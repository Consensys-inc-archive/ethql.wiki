The following fields can be queried on a transaction. For information on each field, search the Document Explorer in the EthQL demo for the 'Transaction' field. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20transaction(hash%3A%20%220x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb%22)%20%7B%0A%20%20%20%20hash%0A%20%20%20%20nonce%0A%20%20%20%20index%0A%20%20%20%20from%20%7B%0A%20%20%20%20%20%20address%0A%20%20%20%20%7D%0A%20%20%20%20to%20%7B%0A%20%20%20%20%20%20address%0A%20%20%20%20%7D%0A%20%20%20%20value%0A%20%20%20%20gasPrice%0A%20%20%20%20gas%0A%20%20%20%20inputData%0A%20%20%20%20status%0A%20%20%20%20block%20%7B%0A%20%20%20%20%20%20hash%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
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
  }
}
```
The example query above returns the following:
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
    hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb",
    nonce: 768,
    index: 67
    from {
      address: "0xBaA705866f77Af9194A8a91B8104438b20272958"
    }
    to {
      address: "0x9e6B2B11542f2BC52f3029077acE37E8fD838D7F"
    }
    value: 0
    gasPrice: 4000000002
    gas: 500000
    inputData: "0xa9059cbb000000000000000000000000f477dc44297101ab68e7f05936d8f0810a2238780000000000000000000000000000000000000000000000000000001c3e0a3a88"
    status: "SUCCESS"
    block {
      hash: "0x7d5a4369273c723454ac137f48a4f142b097aa2779464e6505f1b1c5e37b5382"
    }
  }
}
```