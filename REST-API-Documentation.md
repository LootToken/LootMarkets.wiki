# API Calls

## Search for a transaction.

**Request**

```
POST /search/<transaction_key>/<address>/<operation>
{
  transaction_key: string  # a the key associated with a transaction
  address: string          # the address who invoked the operation
  operation: string        # the contract operation to search for 
}
```
Response

Success: 200 OK
```
{
  tx_found: bool # was the transaction found
  was_operation_complete: bool  # was the operation successfully completed 
}
```