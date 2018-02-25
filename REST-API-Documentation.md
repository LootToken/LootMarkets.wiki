# API Calls

## Search for a transaction.

**Request**

```
POST /search/<transaction_key>/<address>/<operation>
{
  transaction_key: string  # A the key associated with a transaction.
  address: string          # The address who invoked the operation.
  operation: string        # The contract operation to search for.
}
```
Response

Success: 200 OK
```
{
  tx_found: bool # Whether the transaction was found.
  was_operation_complete: bool  # Whether the operation successfully completed. 
}
```

## Get the inventory of an address.

**Request**

```
GET /inventory/<address>
{
  address: string  # The address to query for their inventory.
}
```
Response

Success: 200 OK
```
{
  address: string  # The address the inventory belongs to.
  inventory: bool  # The inventory of the address.
}
```

## Give an address items.

**Request**

```
POST /inventory/give/<address>/<item_ids>
{
  address: string     # The address to give items to.
  item_ids: string    # The items to give the address in format e.g. "1,2,3,4,5,6"
}
```
Response

Success: 200 OK
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction
}
```

## Remove an item from an address.
**Request**

```
POST /inventory/remove/<address>/<item_id>
{
  address: string  # The address to remove the item from.
  item_id: string    # The item_id to remove from 
}
```
Response

Success: 200 OK
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction
}
```


## Transfer an item from an address, to an address.

**Request**

```
POST /inventory/trade/<address_from>/<address_to>/<item_id>
{
  address_from: string    # The address sending the item.
  address_to: string      # The address receiving the item.
  item_id: string         # The item_id being sent.
}
```
Response

Success: 200 OK
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

# Marketplace Calls

## Get the owner of the marketplace.

**Request**

```
GET /market/owner/<marketplace>
{
  marketplace: string  # The name of the marketplace to query the owner of.
}
```
Response

Success: 200 OK
```
{
     marketplace: string #The name of the marketplace.
     owner: string       #The address of the owner of the marketplace.
}
```

## Buy an offer on a marketplace.

**Request**

```
GET /market/buy/<address>/<offer_id>
{
  address: string  # The address of the player buying the item.
  offer_id: string # The id of the offer being bought.
}
```
Response

Success: 200 OK
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

## Buy an offer on a marketplace.

**Request**

```
GET /market/buy/<address>/<offer_id>
{
  address: string  # The address of the player buying the item.
  offer_id: string # The id of the offer being bought.
}
```
Response

Success: 200 OK
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```



