```
DELETE /api/deleteBook/{bookId}
```

Returns the status.

## Parameters

### JSON Body Parameters

| Field  | Data Type | Description                 |
| ------ | --------- | --------------------------- |
| bookId | String    | The id of the deleted book. |

## Example

### Request

```
DELETE https://localhost:8080/api/deleteBook
JSON Parameters:
{
    "bookId": "cjfx4leqo"
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": null
}
```