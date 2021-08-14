```
PUT /api/changeBookName
```

Returns the [book](Book-Object) with the name changed.

## Parameters

### JSON Body Parameters

| Field       | Data Type | Description                 |
| ----------- | --------- | --------------------------- |
| bookId      | String    | The id of the current book. |
| newBookName | String    | The new name of the book.   |

## Example

### Request

```
PUT https://localhost:8080/api/changeBookName
JSON Parameters:
{
    "bookId": "cjfx4leqo",
    "newBookName": "curved_GPA"
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": {
        "book": {
            "name": "curved_GPA",
            "id": "cjfx4leqo",
            "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg",
            "lastModified": "1526212800",
            "createdTime": "1482624000"
        }
    }
}
```