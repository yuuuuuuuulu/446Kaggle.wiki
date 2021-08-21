```
DELETE /api/dropTable
```

 Return a status indicates whether the operation has been successfully done or not.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
|tableName|String|The actual name of the table.|


### Request



```
DELETE https://localhost:8080/api/dropTable
JSON Parameters:
{
    "tableName":"_sdfweokjfd_Student"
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