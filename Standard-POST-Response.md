``A post response will be a JSON formatted field that contains the following properties:
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Succeeded:bool</td>
    <td>Whether the operation succeeded</td>
  </tr>
  <tr>
    <td>Code:int</td>
    <td>The error code associated with the exception. This number is 200 if the operation succeeds</td>
  </tr>
  <tr>
    <td>Message:string</td>
    <td>The user friendly message representation of the problem</td>
  </tr>
  <tr>
    <td>Information:string</td>
    <td>Extra info. Varies from operation to operation.</td>
  </tr>
  <tr>
    <td>Payload:dynamic</td>
    <td>The payload that is returned if the operation is successful</td>
  </tr>
</table>