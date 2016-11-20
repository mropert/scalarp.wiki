The JSON schema used for communication between the C++ application and the chromium app.

If a tag is found, the schema is the following :

```json```
{
    "scalarp":
    {
        "version": "X.Y.Z",
        "libnfc-version": "1.2.3",
        "nfc-reader": "READER NAME",
        "nfc-tag":
        {
            "uuid": "deadbeef",
            "type": "Tag Type",
            "data":
            {
                "size": "16",
                "data": "00112233445566778899AABBCCDDEEFF"
            }
        },
        "status":
        {
            "code": "SUCCESS"
        }
    }
}
```

In case of error, the json will display 

```json```
{
    "scalarp":
    {
        "version": "X.Y.Z",
        "libnfc-version": "1.2.3",
        "status":
        {
            "code": "ERROR",
            "message": "Error Message"
        }
    }
}
```