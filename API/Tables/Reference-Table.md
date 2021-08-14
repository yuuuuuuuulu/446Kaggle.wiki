```
POST /api/referenceTable
```

Given a shared link of table which created by other user. Reference it to a new local table.

Return a status indicates whether the operation has been successfully done or not.
## Parameters

### JSON Body Parameters

| Field      | Data Type | Description                                  |
| ---------- | --------- | -------------------------------------------- |
| displayName | String    | The new local display name of the linked table.                  |
| link      | String      | A unique shared link for the referenced table. You can get this link from getTables, getCells, createTable and linkTable.|
### Request

```
POST https://localhost:8080/api/referenceTable
JSON Parameters:
{
    "displayName":"mangeshTable",
    "link":"vjh6u3yqsFYTAMONBUX"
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