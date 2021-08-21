```
POST /api/unlinkTable
```

 Return a status indicates whether the operation has been successfully done or not.

## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                        |
| ---------- | --------- | -------------------------------------------------- |
|linkTableId|String|The unique linkTableId corresponding to a table and a region of sheet.|

### Request

```
POST https://localhost:8080/api/linkTable
JSON Parameters:
{
    "linkTableId":"tjh5si3w6"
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