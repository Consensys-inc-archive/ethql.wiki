The following parameters can be queried on a transaction. For details on each parameter, please see below.

```graphql
{
  transaction(hash: "0xdccbeb289f6630fd76fa2681837422fda9f76449653aa750d4e6b2822cf300fd") {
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
    logs {
      account {
        address
      }
      topics
      data
    }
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
```
