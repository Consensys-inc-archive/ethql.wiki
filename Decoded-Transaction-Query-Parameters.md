The following decoded parameters can be queried on a transaction. For details on each parameter, please see below.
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
### `entity`
Type: Entity

Returns the entity this transaction refers to. See documentation on the Entity type.

### `standard`
Type: String

Returns the ERC standard (or official name) this transaction appears to comply with.

### `operation`
Type: String

Returns the name of the function invoked in this transaction.