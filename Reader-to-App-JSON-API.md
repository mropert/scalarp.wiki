The JSON schema used for communication between the C++ application and the chromium app.

If a tag is found, the schema is the following :

```json```
{
    "scalarp":
    {
        "version": "0.1.0",
        "libnfc-version": "1.7.1",
        "nfc-reader": "ACS \/ ACR122U PICC Interface",
        "nfc-tag":
        {
            "uuid": "0ebbbb80",
            "type": "MIFARE CLASSIC 1K",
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