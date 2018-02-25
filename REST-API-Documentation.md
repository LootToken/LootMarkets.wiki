# API Calls

## Inventory Calls

### Search for a transaction, used for in game smart contract event notification.

**Request**

```
GET /search/<transaction_key>/<address>/<operation>
{
  transaction_key: string  # A unique key associated with a transaction.
  address: string          # The address who invoked the operation.
  operation: string        # The contract operation to search for.
}
```

**Response**

Success: ```200 OK```
```
{
  tx_found: bool                # Whether the transaction was found.
  operation_complete: bool      # Whether the smart contract operation was successful.
}
```

### Get the inventory of an address on a marketplace.

**Request**

```
GET /inventory/<address>
{
  address: string  # The address to get the inventory of.
}
```

**Response**

Success: ```200 OK```
```
{
  address: string  # The address the inventory belongs to.
  inventory: bool  # The inventory of the address.
}
```

### Give an address items on a marketplace.

**Request**

```
POST /inventory/give/<address>/<item_ids>
{
  address: string     # The address to give items to.
  item_ids: string    # The items to give the address, each id separated by a comma.
}
```

**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

### Remove an item from an address on a marketplace.

**Request**

```
POST /inventory/remove/<address>/<item_id>
{
  address: string    # The address to remove the item from.
  item_id: string    # The id of the item to remove from the address.
}
```
**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```


### Transfer an item from an address, to an address on a marketplace.

**Request**

```
POST /inventory/trade/<address_from>/<address_to>/<item_id>
{
  address_from: string    # The address sending the item.
  address_to: string      # The address receiving the item.
  item_id: int            # The item_id being sent.
}
```

**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

## Marketplace Calls

### Get the owner of a marketplace.

**Request**

```
GET /market/owner/<marketplace>
{
  marketplace: string  # The name of the marketplace to get the owner of.
}
```

**Response**

Success: ```200 OK```
```
{
  marketplace: string    # The name of the marketplace.
  owner: string          # The address of the owner of the marketplace.
}
```


### Buy an offer on a marketplace.

**Request**

```
POST /market/buy/<address>/<offer_id>
{
  address: string     # The address of the player buying the item.
  offer_id: string    # The id of the offer being bought.
}
```

**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```


### Put an offer on a marketplace.

**Request**

```
POST /market/put/<address>/<item_id>/<price>
{
  address: string  # The address of the player putting the item.
  offer_id: string # The id of the item the player wants to sell.
  price: int       # The price of the item in LOOT the player has specified.
}
```

**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

### Cancel an offer on a marketplace.

**Request**

```
POST /market/cancel/<address>/<offer_id>'
{
  address: string     # The address of the player cancelling the item.
  offer_id: string    # The id of the offer being cancelled.
}
```

**Response**

Success: ```200 OK```
```
{
  transaction_key: string # The transaction key used to search for the details of a transaction.
}
```

### Get all the offers on a marketplace.

**Request**

```
GET /market/get
```

***Response***

Success: ```200 OK```
```
{
       offers: list        # The list of offer ids that are on the marketplace.
       timeOffersUpdated": # The time the offers were last updated at in the cache.
}
```

### Get the details of an offer on a marketplace.

**Request**
```
GET /market/get/<offer_id>
{
  offer_id: string  # The id of the offer to get on a marketplace.
}
```
**Response**

Success: ```200 OK```
```
{
     offer: list A list containing the information about the offer retrieved.
}
```

## Wallet calls

### Get the LOOT balance of an address.

**Request**

```
GET /wallet/<address>
{
  address: string  # The address to get the LOOT balance of.
}
```

**Response**

Success: ```200 OK```
```
{
     offer: int    # The LOOT balance of the address.
}
```

### Create a new wallet.

**Request**

```
POST /wallets/create
{
  password: string  # Minimum 8 characters.
}
```

**Response**

```
Success: ```200 OK```

{
  address: string   # A new address.
  nep2_key: string  # NEP2 encrypted private key.
}
```

### Claim the GAS in the API wallet.

**Request**

```
POST /wallets/
{
  password: string  # Minimum 8 characters.
}
```

**Response**

Success: ```200 OK```
```
{
  address: string   # A new address.
  nep2_key: string  # NEP2 encrypted private key.
}
```

# Error Handling
## When an error occurs, all API requests return a 4xx status code and the following error payload:
```
{
  errorCode: int,       # Error-code.
  errorMessage: string  # A description of the problem.
}
```
API Authentication
All requests must send a valid access token in the HTTP header Authorization with this format: ```Bearer {access-token}```. An example header would look like this:

```Authorization: Bearer 0271b072-80bc-4231-9a73-1f11472fa7fd```
If the API request does not include a valid access token, the REST api returns ```403 Forbidden```.