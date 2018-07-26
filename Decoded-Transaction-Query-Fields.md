The following fields can be queried on a transaction. For information on each field, search the Document Explorer in the EthQL demo for the 'Transaction' field. [Fiddle with this query.](https://ethql-alpha.infura.io/graphql?query=%7B%0A%20%20transaction(hash%3A%20%220x7cc930cef131502bb78c13012caf0d99117892601b81fb95958aac98191fe6fb%22)%20%7B%0A%20%20%20%20decoded%20%7B%0A%20%20%20%20%20%20entity%0A%20%20%20%20%20%20standard%0A%20%20%20%20%20%20operation%0A%20%20%20%20%20%20__typename%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A)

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