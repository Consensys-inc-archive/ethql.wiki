The following parameters can be queried on a block. For details on each parameter, please see [EthQL demo](https://ethql-alpha.infura.io/graphql).
```graphql
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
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
{
  transaction(hash: "0x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb") {
    decoded {
      entity: "token"
      standard: "ERC20"
      operation: "transfer"
      __typename: "ERC20Transfer"
    }
  }
}
```