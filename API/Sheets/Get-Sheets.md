```
GET /api/getBooks/{bookId}
```

Returns a list of [sheets](Sheet-Object) within the current book.

## Parameters

### Path Parameters

bookId

## Example

### Request

```
GET https://localhost:8080/api/getSheets/cjfx4leqo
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
            },
            {
                "name": "Grade",
                "numRow": 200,
                "numCol": 50
            }
        ]
    }
}
```