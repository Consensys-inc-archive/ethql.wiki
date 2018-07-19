### `enum BlockTag`

Named block identifiers; either `EARLIEST`, `LATEST`, `PENDING`.

## type Storage

### `value(at)`
Input: `at: Int`

Type: String

Gets the value at this storage slot.

### `solidityMap(at, keyType)`
Input: `at: Int`, `keyType: KeyType`

Type: SolidityMap

Steps into a map at this storage slot. keyType can be address, number, or string.

### `solidityFixedArray(at)`
Input: `at: Int`

Type: SolidityFixedArray

Steps into a fixed array at this storage slot.

### `solidityDynamicArray(at)`
Input: `at: Int`

Type: SolidityDynamicArray

Steps into a dynamic array at this storage slot.

## enum TransactionStatus

"FAILED": Transaction failed.

"SUCCESS": Transaction was successful.

## enum KeyType

## enum Entity

## enum AccountType

## enum Unit