```
DELETE /api/deleteSheet
```

Return the ordered list of [sheets](Sheet-Object) without the deleted sheet.

## Parameters

### JSON Body Parameters

| Field     | Data Type | Description                    |
| --------- | --------- | ------------------------------ |
| bookId    | String    | The id of the current book.    |
| sheetName | String    | The name of the deleted sheet. |

## Example

### Request

```
DELETE https://localhost:8080/api/deleteSheet
JSON Parameters:
{
    "bookId": "cjfx4leqo",
    "sheetName": "Grade"
}
```

### Response

```json
{
    "status": "success",
    "message": null,
    "data": {
        "sheets": [
            {
                "name": "Student",
                "numRow": 300,
                "numCol": 100
            },
            {
                "name": "Course",
                "numRow": 500,
                "numCol": 50
            }
        ]
    }
}
```