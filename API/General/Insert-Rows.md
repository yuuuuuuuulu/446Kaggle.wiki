```
PUT /api/insertRows
```

Insert rows between two positions start row and end row.

## Parameters

### JSON Body Parameters

| Field     | Data Type | Description                          |
| --------- | --------- | ------------------------------------ |
| bookId    | String    | The id of the current book.          |
| sheetName | String    | The name of the current sheet.       |
| startRow  | Integer   | The start position of the insertion. |
| endRow    | Integer   | The end position of the insertion.   |

### Request

```
PUT https://localhost:8080/api/insertRows
JSON Parameters:
{
    "bookId": "cjfx4leqo",
    "sheetName": "Grade",
    "startRow": 0,
    "endRow": 5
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