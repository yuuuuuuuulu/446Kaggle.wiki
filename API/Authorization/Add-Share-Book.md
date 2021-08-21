```
POST /api/addShareBook
```

Add the book given the book share link to the user's booklist.

## Parameters

### JSON Body Parameters

| Field | Data Type | Description                  |
| ----- | --------- | ---------------------------- |
| link  | String    | The shared link of the book. |

### Request

```
POST https://localhost:8080/api/addShareBook
{
    "link": "1c85VcE5HSJmFHnk3kPlbCwOpVV1JL6dGvo5ZcMB8WJg"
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
