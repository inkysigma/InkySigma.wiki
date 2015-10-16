A post response will be a JSON formatted field that contains the following properties:
| Field              | Description                                                                                |
|--------------------|--------------------------------------------------------------------------------------------|
| Succeeded:bool     | Whether the operation succeeded                                                            |
| Code:int           | The error code associated with the exception. This number is 200 if the operation succeeds |
| Message:string     | The user friendly message representation of the problem                                    |
| Information:string | Extra info. Varies from operation to operation.                                            |
| Payload:dynamic    | The payload that is returned if the operation is successful                                |
