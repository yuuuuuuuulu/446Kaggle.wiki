```
PUT /api/insertCols
```

Insert columns between two positions start column and end column.

## Parameters

### JSON Body Parameters

| Field     | Data Type | Description                          |
| --------- | --------- | ------------------------------------ |
| bookId    | String    | The id of the current book.          |
| sheetName | String    | The name of the current sheet.       |
| startCol  | Integer   | The start position of the insertion. |
| endCol    | Integer   | The end position of the insertion.   |

### Request

```
PUT https://localhost:8080/api/insertCols
JSON Parameters:
{
    "bookId": "cjfx4leqo",
    "sheetName": "Grade",
    "startCol": 0,
    "endCol": 5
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